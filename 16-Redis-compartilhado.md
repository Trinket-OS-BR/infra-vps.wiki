# 16. Redis compartilhado

Um único Redis para vários produtos, **sem que um enxergue ou apague os dados do outro**. O isolamento é feito por **usuário ACL com prefixo de chave**: cada produto ganha um usuário que só alcança chaves e canais começando com `<produto>:`.

```
app A ──(usuário a, chaves "a:*")──┐
app B ──(usuário b, chaves "b:*")──┼──► platform-redis (rede interna `data`, porta 4131, sem porta no host)
administrador (só docker exec)  ───┘
```

## 16.1 Por que ACL com prefixo (e não bancos numerados)

| Opção | Isolamento | Problema |
|---|---|---|
| Bancos numerados (`SELECT 1`, `2`...) | **nenhum**: qualquer cliente troca de banco | só organiza, não protege |
| **Usuário ACL + prefixo de chave** (adotado) | o Redis recusa qualquer chave ou canal fora do prefixo | o app precisa prefixar as chaves |
| Uma instância por produto | total, inclusive de memória | mais contêineres e mais memória parada |

O que o usuário de um produto **não** pode: ler ou escrever chaves de outro prefixo, publicar em canal alheio, listar chaves (`KEYS`, `SCAN`), trocar de banco (`SELECT`), ver estatísticas (`INFO`), mudar configuração (`CONFIG`), apagar tudo (`FLUSHALL`, `FLUSHDB`) e qualquer comando administrativo ou perigoso. O usuário `default` fica **desligado**.

## 16.2 Subir

```bash
cd /srv/infra-vps
git pull
cp platform/redis/.env.example platform/redis/.env
sed -i "s/^REDIS_ADMIN_PASSWORD=.*/REDIS_ADMIN_PASSWORD=$(openssl rand -hex 24)/" platform/redis/.env
chmod 600 platform/redis/.env
scripts/up.sh platform/redis
```

A senha do administrador é gerada na VPS e **nunca impressa**. Use só letras e números (hex): outros caracteres quebram o arquivo de ACL criado na primeira subida.

## 16.3 Criar o usuário de um produto

```bash
scripts/redis-create-user.sh <produto> /srv/secrets/<produto>-redis.env
```

O arquivo (modo 600) contém:

```
REDIS_URL=redis://<produto>:<senha>@platform-redis:4131
REDIS_KEY_PREFIX=<produto>:
```

Entregue o arquivo ao app pelo `env_file` do `compose.yaml` (e não anexando ao `.env.production`: o deploy do CI **reescreve** esse arquivo a cada entrega e o que foi acrescentado à mão se perde):

```yaml
    env_file:
      - .env.production
      - /srv/secrets/<produto>-redis.env
    networks: [data, proxy]
```

Coloque o app na rede `data` e prefixe as chaves. Se o framework pede host, porta, usuário e senha separados, um pequeno script que monte o arquivo a partir dos de `/srv/secrets` resolve (o app de referência faz assim, em `make-infra-env.sh`). As permissões ficam salvas no volume (`ACL SAVE`) e sobrevivem a reinícios.

## 16.4 Regras para os apps

1. **Prefixe toda chave e todo canal** com `<produto>:`. Sem o prefixo, o Redis recusa com `NOPERM`.
2. **Use TTL em cache e sessões.** A política `volatile-lru` só descarta chaves com TTL; sem TTL, a chave nunca é descartada.
3. Não dependa de `KEYS`, `SCAN`, `SELECT` nem `INFO`. Em clientes que consultam `INFO` ao conectar (ex.: a verificação de "pronto" do `ioredis`), desligue essa verificação.
4. Se a memória encher com chaves sem TTL, a **escrita falha** (em vez de perder dado): dimensione o teto (`maxmemory`) e o TTL.

| Biblioteca | Como prefixar |
|---|---|
| `ioredis` | opção `keyPrefix: "<produto>:"` (e `enableReadyCheck: false`) |
| `node-redis` | prefixe no código ou crie um *wrapper* de chaves |
| Sessões, cache de framework | configure o prefixo (`prefix`/`keyPrefix`) com o mesmo valor |

> **Filas que exigem `noeviction`** (por exemplo, bibliotecas de fila de jobs) não combinam com o cache compartilhado, porque o teto e a política de descarte são **globais**. Para elas, suba uma instância própria (copie `platform/redis` com outro nome e porta).

## 16.5 Provar que está isolado

```bash
scripts/redis-selftest.sh
```

O script cria dois usuários temporários, tenta cruzar as fronteiras (ler e escrever no prefixo do outro, publicar no canal alheio, `KEYS`, `SCAN`, `SELECT`, `FLUSHALL`, `CONFIG`, acesso sem usuário) e apaga tudo no fim. Deve terminar com `TUDO ISOLADO`. Rode depois de qualquer mudança em `redis.conf` ou no script de usuários.

## 16.6 Verificação

```bash
docker ps --filter name=platform-redis --format '{{.Names}}\t{{.Status}}'
docker exec platform-redis sh -c 'REDISCLI_AUTH="$REDIS_ADMIN_PASSWORD" redis-cli -p 4131 --user admin ACL USERS'
```

Deve mostrar `healthy` e os usuários `admin`, `default` e um por produto.

## 16.7 Limites e cuidados

| Assunto | Situação |
|---|---|
| Memória | teto de 256 MB compartilhado (`maxmemory`); o contêiner tem folga para a persistência |
| Persistência | AOF a cada segundo, mais RDB periódico, no volume `platform-redis-data` |
| Backup | **não** coberto pelo Restic desta receita: trate o Redis como cache. Se algum produto guarda dado que não pode perder, use o PostgreSQL |
| Vizinho barulhento | um produto que enche a memória afeta todos (teto global); monitore o uso |
| Senha do administrador | a do `.env` vale só na **primeira** subida (cria o arquivo de usuários). Para trocar: `ACL SETUSER admin resetpass >nova`, `ACL SAVE` e **depois** o `.env`, senão o healthcheck falha (comando padrão do Redis; não testado nesta receita) |
| Rotação de senha | `ACL SETUSER <produto> resetpass ">novasenha"` (sem `resetpass`, a senha antiga continua valendo) e atualize o arquivo do produto |
| Remover um produto | `ACL DELUSER <produto>`, `ACL SAVE` e apagar as chaves `<produto>:*` |

## 16.8 Olhar os dados com o Redis Insight

A porta do Redis **não é publicada**. A ferramenta gráfica (Redis Insight) passa por um **túnel SSH** até o contêiner, o mesmo método do [DBeaver](13-Acessar-o-banco-pelo-DBeaver). Nunca abra a porta do Redis na internet para facilitar: a segurança passaria a depender só da senha.

### Usuário só de leitura para o Insight

O usuário do produto tem `-scan` e `-@dangerous` de propósito, então o Insight conecta mas **não lista chaves** (`NOPERM ... 'scan'`). Para navegar, crie um usuário de leitura **restrito ao prefixo do produto**, pelo administrador (as senhas são geradas na VPS e nunca impressas):

```
ACL SETUSER insight on >SENHA ~<produto>:* resetchannels -@all +@read +@connection +scan +info +type +ttl +pttl +dbsize +memory|usage +command|count +command|docs
ACL SAVE
```

Prove os limites com o próprio usuário: `SCAN` e `INFO` funcionam; `SET` e `GET` de chave fora do prefixo dão `NOPERM`. Guarde a credencial em `/srv/secrets/<produto>-redis-insight.env` (modo 600) e leia-a no seu terminal, **nunca no chat**.

| Cuidado | Detalhe |
|---|---|
| `SCAN` mostra **nomes** de chaves de outros produtos | a ACL protege os **valores**, não a lista. Com um único produto no Redis não há exposição; ao colocar outro, reavalie |
| Sem escrita | limpar uma chave (um bloqueio de rate limit, por exemplo) exige outro usuário ou o administrador |

### Túnel

O túnel precisa do **IP do contêiner na rede `data`**, que muda se ele for recriado. O script abaixo resolve o IP a cada conexão e **reconecta sozinho** se a ligação cair (`redis-tunnel`, em uma pasta do seu `PATH`):

```bash
#!/usr/bin/env bash
HOST=<alias-ssh-da-vps>
PORT=${1:-6380}
while true; do
  IP=$(ssh -o BatchMode=yes "$HOST" "docker inspect -f '{{(index .NetworkSettings.Networks \"data\").IPAddress}}' platform-redis" 2>/dev/null)
  if [ -z "$IP" ]; then echo "sem IP do Redis; nova tentativa em 10s"; sleep 10; continue; fi
  echo "túnel 127.0.0.1:$PORT -> $IP:4131"
  ssh -N -o BatchMode=yes -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 -o ServerAliveCountMax=3 \
      -L "127.0.0.1:$PORT:$IP:4131" "$HOST"
  echo "túnel caiu; reconectando em 5s"; sleep 5
done
```

### No Insight

Host `127.0.0.1`, porta `6380`, usuário `insight` e a senha do arquivo. **Não** cole a URL com o nome interno do contêiner (`redis://...@platform-redis:4131`): o nome só existe dentro da rede Docker e dá `Could not connect to platform-redis:4131`. O Insight também tem aba SSH própria, que abre o túnel sozinho, mas exige informar o IP do contêiner (que pode mudar).

| Sintoma | Causa | Correção |
|---|---|---|
| `Could not connect to platform-redis:4131` | nome interno do Docker colado na conexão | usar `127.0.0.1` e a porta do túnel |
| `connection refused` com o túnel aberto | o contêiner foi recriado e o IP mudou | reiniciar o `redis-tunnel` (ele resolve o IP de novo) |
| `NOPERM ... 'scan'` | conectou com o usuário do produto | conectar com o usuário `insight` |

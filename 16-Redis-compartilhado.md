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

Acrescente ao `.env.production` do app (`cat /srv/secrets/<produto>-redis.env >> .env.production`), coloque o app na rede `data` e prefixe as chaves. As permissões ficam salvas no volume (`ACL SAVE`) e sobrevivem a reinícios.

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
| Rotação de senha | `ACL SETUSER <produto> resetpass ">novasenha"` (sem `resetpass`, a senha antiga continua valendo) e atualize o arquivo do produto |
| Remover um produto | `ACL DELUSER <produto>`, `ACL SAVE` e apagar as chaves `<produto>:*` |

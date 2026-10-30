# 13. Acessar o banco pelo DBeaver

O PostgreSQL **não tem porta aberta** na VPS: ele vive na rede interna `data`. Para olhar os dados com uma ferramenta gráfica, o DBeaver passa por um **túnel SSH** até o contêiner. Nunca publique a porta do banco para facilitar.

## Antes de começar

- Instale o [DBeaver Community](https://dbeaver.io/download/) (gratuito) no seu computador.
- Tenha à mão: o administrador do PostgreSQL (`platform_admin`, página 6), o usuário SSH comum (`deploy`) e a **chave privada** do acesso (o arquivo sem `.pub`, criado na página 2).
- Os comandos `docker` abaixo supõem que o seu usuário está no grupo `docker` (página 4); sem isso, use `sudo docker`.

## 13.1 Usuário só de leitura

Para o dia a dia, use um usuário que lê tudo e **não escreve**. O administrador (`superusuário`) fica para tarefas administrativas.

**Criar** (na VPS). A senha é gerada na hora e gravada em um arquivo de modo 600; nada é impresso:

```bash
umask 077; P=$(openssl rand -hex 24); echo "CREATE ROLE <usuario_leitura> LOGIN PASSWORD '$P' NOSUPERUSER NOCREATEDB NOCREATEROLE; GRANT pg_read_all_data TO <usuario_leitura>;" | docker exec -i platform-postgres psql -p 4130 -U <admin> -d postgres && printf 'USER=<usuario_leitura>\nPASSWORD=%s\n' "$P" | sudo tee /srv/secrets/<usuario_leitura>.env >/dev/null && unset P
```

**Liberar a conexão em cada banco.** Os bancos da plataforma negam acesso por padrão (`REVOKE ... FROM PUBLIC`), e `pg_read_all_data` não inclui o direito de conectar:

```bash
for db in $(docker exec platform-postgres psql -p 4130 -U <admin> -d postgres -Atc "select datname from pg_database where datallowconn"); do docker exec platform-postgres psql -p 4130 -U <admin> -d postgres -qc "GRANT CONNECT ON DATABASE \"$db\" TO <usuario_leitura>"; done
```

Rode a segunda parte **de novo a cada banco novo** (ou inclua no script que cria bancos).

**Ler a senha para colar no DBeaver** (sem passar por chat):

```bash
sudo sed -n 's/^PASSWORD=//p' /srv/secrets/<usuario_leitura>.env
```

Para escrita, troque `pg_read_all_data` por `pg_write_all_data`; prefira manter leitura no dia a dia.

## 13.2 Descobrir o endereço do contêiner

```bash
docker inspect -f '{{(index .NetworkSettings.Networks "data").IPAddress}}' platform-postgres
```

O endereço pode mudar se o contêiner for recriado; se o DBeaver parar de conectar, rode de novo e atualize o campo *Host*.

## 13.3 Configurar o DBeaver

**Aba Principal**

| Campo | Valor |
|---|---|
| Host | o IP do passo 13.2 |
| Porta | `4130` |
| Banco de dados | `postgres` (a árvore lista todos os bancos se *Exibir todos os bancos* estiver marcado) |
| Usuário / Senha | o usuário de leitura e a senha lida acima |

**Aba SSH** (botão *SSH, SSL...* no topo → SSH)

| Campo | Valor |
|---|---|
| Use SSH Tunnel | marcado |
| Host/IP e porta | IP da VPS, `22` |
| Usuário | usuário de acesso (nunca root) |
| Método | Chave pública |
| **Chave privada** | o arquivo **sem** `.pub` |
| Frase de acesso | a da chave, se tiver |

## 13.4 Erros comuns

| Mensagem | Causa | Correção |
|---|---|---|
| `SSH public key authentication failed` | foi escolhido o arquivo `.pub` | escolher a chave **privada** (sem extensão) |
| `invalid privatekey` | DBeaver antigo | atualizar; não converter a chave |
| timeout / `connection refused` no banco | o IP do contêiner mudou | refazer o passo 13.2 |
| `password authentication failed` | senha copiada com espaço ou linha extra | reler com o comando de leitura da senha |
| `permission denied for database` | faltou o `GRANT CONNECT` naquele banco | repetir a segunda parte do 13.1 |
| `Connection ... timed out` com o **IP público** no Host | a porta do banco não está aberta (de propósito) | usar o IP do contêiner e o túnel SSH |

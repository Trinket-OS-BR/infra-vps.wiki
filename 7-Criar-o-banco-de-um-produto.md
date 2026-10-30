# 7. Criar o banco de um produto

Cada produto tem **um banco e um usuário próprios**; o usuário só enxerga o seu banco.

```bash
cd /srv/infra-vps
scripts/postgres-create-db.sh <produto> /srv/secrets/<produto>-db.env
```

O script gera a senha, cria o usuário e o banco, grava as credenciais no arquivo indicado (modo 600) e **não imprime a senha**. O arquivo contém:

```
DATABASE_URL=postgresql://<produto>:<senha>@platform-postgres:4130/<produto>
DATABASE_SSL=false
```

A aplicação entra na rede `data` e usa esse `DATABASE_URL`, carregado pelo `env_file` do `compose.yaml` (o arquivo de `/srv/secrets` não vai no secret do CI, porque o deploy reescreve o `.env.production`); o nome `platform-postgres` só resolve dentro das redes Docker.

**Verificação:**

```bash
docker exec platform-postgres psql -p 4130 -U <USUARIO-ADMIN> -d postgres -c '\l'
```

O banco `<produto>` aparece na lista. Não rode o script de novo para o mesmo nome: ele se recusa a sobrescrever o arquivo.

**Perdeu o arquivo de conexão?** A senha não pode ser lida de volta; é preciso redefini-la no banco e regravar o arquivo. Os comandos abaixo espelham o que o script faz, mas **não foram executados em um servidor de teste**: confira num produto sem dados antes de usar num real.

```bash
umask 077
pass=$(openssl rand -hex 24)
docker exec -i platform-postgres psql -p 4130 -U <USUARIO-ADMIN> -d postgres -v ON_ERROR_STOP=1 -v name=<produto> -v pass="$pass" <<'SQL'
SELECT format('ALTER ROLE %I PASSWORD %L', :'name', :'pass') \gexec
SQL
printf 'DATABASE_URL=postgresql://<produto>:%s@platform-postgres:4130/<produto>\nDATABASE_SSL=false\n' "$pass" > /srv/secrets/<produto>-db.env
```

Depois atualize o segredo que o app já usa (no GitHub, se o deploy o entrega) e reinicie o serviço. Nada disso imprime a senha.

## Migrar dados de um banco existente

```bash
# no servidor de origem (ou por túnel): dump
pg_dump -Fc -h <HOST-ORIGEM> -p <PORTA> -U <USUARIO> <BANCO> > banco.dump
# na VPS: restaurar
docker exec -i platform-postgres pg_restore -p 4130 -U <USUARIO-ADMIN> -d <produto> --no-owner --role=<produto> < banco.dump
```

Faça isso com a aplicação parada, para o dump e o restore não divergirem.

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

A aplicação entra na rede `data` e usa esse `DATABASE_URL`; o nome `platform-postgres` só resolve dentro das redes Docker.

**Verificação:**

```bash
docker exec platform-postgres psql -p 4130 -U <USUARIO-ADMIN> -d postgres -c '\l'
```

O banco `<produto>` aparece na lista. Não rode o script de novo para o mesmo nome: ele se recusa a sobrescrever o arquivo.

## Migrar dados de um banco existente

```bash
# no servidor de origem (ou por túnel): dump
pg_dump -Fc -h <HOST-ORIGEM> -p <PORTA> -U <USUARIO> <BANCO> > banco.dump
# na VPS: restaurar
docker exec -i platform-postgres pg_restore -p 4130 -U <USUARIO-ADMIN> -d <produto> --no-owner --role=<produto> < banco.dump
```

Faça isso com a aplicação parada, para o dump e o restore não divergirem.

# 8. Backup e restauração

> Backup que nunca foi restaurado não conta como backup. Faça a restauração de teste uma vez.

## 8.1 Backup

```bash
scripts/postgres-backup.sh                              # /srv/backups/postgres, 7 dias
scripts/postgres-backup.sh /srv/backups/postgres 14     # retenção de 14 dias
```

Gera um `.sql.gz` por banco e apaga os mais antigos que o prazo. Agendamento diário, no `crontab -e` do usuário `deploy`:

```
0 3 * * * /srv/infra-vps/scripts/postgres-backup.sh >> /srv/backups/backup.log 2>&1
```

## 8.2 Restauração de teste

Use um banco descartável, nunca o de produção:

```bash
docker exec platform-postgres createdb -p 4130 -U <USUARIO-ADMIN> teste_restore
gunzip -c /srv/backups/postgres/offer-<data>.sql.gz | docker exec -i platform-postgres psql -p 4130 -U <USUARIO-ADMIN> -d teste_restore
docker exec platform-postgres psql -p 4130 -U <USUARIO-ADMIN> -d teste_restore -c '\dt'
docker exec platform-postgres dropdb -p 4130 -U <USUARIO-ADMIN> teste_restore
```

**Verificação:** as tabelas aparecem no banco de teste.

## 8.3 Cópia fora da VPS

Os dumps na própria VPS não protegem contra perder o servidor. Copie periodicamente para outro lugar (por exemplo `scp` para o seu computador ou um bucket).

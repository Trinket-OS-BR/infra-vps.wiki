# 8. Backup e restauração

> Backup que nunca foi restaurado não conta como backup. Faça a restauração de teste uma vez por banco.

O mesmo mecanismo serve para **qualquer banco PostgreSQL em contêiner**, em qualquer servidor onde o repositório esteja clonado, cada um com a sua **agenda** e a sua **retenção**. Os dumps vão para um bucket **Cloudflare R2** (compatível com S3).

```
cron (agenda do banco) ─► backup-run.sh <nome> ─► pg_dump -Fc ─► verifica ─► R2
                                                         └─ cópia local curta (2 dias)
```

## 8.1 Credenciais do R2 (uma vez por servidor)

Crie no R2 uma chave de API com acesso **só ao bucket de backups** (leitura e escrita nesse bucket). Depois, no servidor:

```bash
sudo mkdir -p /srv/secrets && sudo chown deploy:deploy /srv/secrets && chmod 700 /srv/secrets
cp /srv/infra-vps/platform/backup/r2.env.example /srv/secrets/r2.env
chmod 600 /srv/secrets/r2.env
nano /srv/secrets/r2.env        # preencha endpoint, bucket e a chave; nunca cole em chat
```

## 8.2 Cadastrar um banco em `backups.list`

Um alvo por linha: `nome | contêiner | porta | usuário admin | banco | agenda (cron) | dias de retenção`.

```
# nome      | contêiner         | porta | admin          | banco     | agenda        | dias
offer       | platform-postgres | 4130  | <USUARIO-ADMIN>| offer     | 0 3 * * *     | 14
meu-sistema | <CONTEINER>       | 5432  | <USUARIO-ADMIN>| meu_banco | 0 */6 * * *   | 7
```

- **Agendas diferentes por banco**: de hora em hora (`0 * * * *`), a cada 6 horas (`0 */6 * * *`), diário (`0 3 * * *`).
- O `contêiner` é o do Postgres daquele servidor, então o mesmo arquivo serve ao servidor novo e a um servidor antigo com outros nomes.
- O arquivo não tem segredos e vai para o Git.

## 8.3 Testar e agendar

```bash
scripts/backup-run.sh offer          # roda uma vez, na hora
scripts/backup-cron.sh               # mostra o bloco de crontab que será instalado
scripts/backup-cron.sh --apply       # instala (só o bloco marcado; o resto do crontab é preservado)
```

O que o `backup-run.sh` faz: `pg_dump` em formato custom (já comprimido), **confere que o dump é legível** (`pg_restore --list`), envia ao R2 em `<prefixo>/<nome>/<banco>-<data UTC>.dump`, apaga do R2 o que passou da retenção e limpa cópias locais com mais de 2 dias. Um lock impede duas execuções do mesmo alvo ao mesmo tempo.

**Verificação:** o arquivo aparece no bucket, `/srv/backups/<nome>/backup.log` mostra `ok` e `crontab -l` contém o bloco `infra-vps backups`.

## 8.4 Restauração de teste

Restaura em um banco **novo** (nunca sobrescreve um existente nem o de produção):

```bash
scripts/backup-restore.sh offer latest teste_restore       # o backup mais recente
scripts/backup-restore.sh offer offer-<data>.dump teste_restore
docker exec <CONTEINER> psql -p <PORTA> -U <USUARIO-ADMIN> -d teste_restore -c '\dt'
docker exec <CONTEINER> dropdb -p <PORTA> -U <USUARIO-ADMIN> teste_restore
```

**Verificação:** as tabelas e a contagem de linhas batem com o esperado.

## 8.5 Em um desastre

1. Suba o Postgres novo (páginas 5 e 6) e configure `/srv/secrets/r2.env`.
2. Cadastre o alvo em `backups.list` e restaure em um banco novo: `scripts/backup-restore.sh <nome> latest <banco>`.
3. Aponte a aplicação para o banco restaurado e valide antes de religar o tráfego.

## Boas práticas

- Frequência = quanto de dado você aceita perder. A cada 6 horas significa até 6 horas de perda.
- A retenção do R2 deve cobrir o tempo que você leva para perceber um problema (dias, não horas).
- Teste a restauração depois de qualquer mudança de versão do PostgreSQL.
- Um aviso de falha (webhook) quando o backup falhar é o próximo passo; hoje a falha fica no `backup.log`.

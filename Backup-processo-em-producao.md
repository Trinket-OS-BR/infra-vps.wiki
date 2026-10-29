# Backup: processo em produção

Registro do procedimento manual que está em produção para o banco de um dos produtos do ecossistema (PostgreSQL em contêiner, agendado a cada 6 horas, com destino no Cloudflare R2). É a origem da abordagem em [8. Backup e restauração](8-Backup-e-restauracao), que o automatiza em `scripts/backup-*.sh`.

Valores específicos (bucket, endpoint, tokens, URLs) foram substituídos por marcadores. Nenhum segredo é registrado aqui.

## Estado

| Item | Configuração |
|---|---|
| Banco | um banco compartilhado, com mais de um schema (produção e preview separados por schema) |
| Dump | `pg_dump -Fc` completo (todos os schemas) |
| Destino | bucket R2 privado, repositório Restic em um prefixo próprio |
| Ferramenta | Restic recente em `/usr/local/bin/restic` |
| Agenda | 00h, 06h, 12h e 18h (`America/Sao_Paulo`), atraso aleatório de até 5 minutos |
| Retenção | 7 dias completos + 4 semanais + 3 mensais |
| Monitor | heartbeat externo, intervalo de 6 horas, tolerância de 30 minutos, alerta por e-mail |

Backups separados por schema **não** foram implementados: pastas e prefixos do R2 não isolam permissões.

## Passo a passo executado

**1. Identificar o contêiner, os bancos e os schemas**

```bash
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'
docker exec <CONTEINER> sh -c 'psql -U "${POSTGRES_USER:-postgres}" -d postgres -Atc "SELECT datname FROM pg_database WHERE NOT datistemplate ORDER BY datname;"'
```

Use `pg_dump` e `pg_restore` do próprio contêiner, para a versão bater com a do servidor.

**2. Primeiro dump manual**, com arquivo parcial e verificação antes de publicar:

```bash
(
  set -eu
  umask 077
  mkdir -p /var/backups/<produto>
  arquivo="/var/backups/<produto>/<banco>-$(date -u +%Y%m%dT%H%M%SZ).dump"
  docker exec <CONTEINER> sh -c 'pg_dump -U "${POSTGRES_USER:-postgres}" -d <BANCO> -Fc' > "${arquivo}.partial"
  docker exec -i <CONTEINER> pg_restore --list < "${arquivo}.partial" > /dev/null
  mv "${arquivo}.partial" "$arquivo"
  ls -lh "$arquivo"
)
```

Ler o índice **não substitui** um teste de restauração.

**3. Bucket e token no R2**: bucket privado, sem URL pública; token `Object Read & Write` restrito ao bucket. Guardar Access Key ID, Secret Access Key e endpoint.

**4. Instalar o Restic atualizado.** O pacote do Ubuntu traz uma versão antiga; o `self-update` com `--output` falha se o destino não existe. O que funcionou:

```bash
apt-get install -y restic
install -m 755 /usr/bin/restic /usr/local/bin/restic
/usr/local/bin/restic self-update
```

Scripts e serviços usam o **caminho absoluto**, para não executar a versão antiga de `/usr/bin`.

**5. Credenciais e senha de criptografia**, em `/etc/<produto>-backup` (700), com os arquivos em modo 600: `r2.env` (chaves e endpoint) e `restic-password`. A senha é digitada com `read -s` e confirmação, e guardada também no gerenciador de senhas. **Sem ela os backups não abrem.**

**6. Inicializar o repositório e enviar o primeiro dump**

```bash
set -a; . /etc/<produto>-backup/r2.env; set +a
export RESTIC_PASSWORD_FILE=/etc/<produto>-backup/restic-password
export RESTIC_REPOSITORY="s3:${R2_ENDPOINT%/}/<BUCKET>/<prefixo>"
/usr/local/bin/restic init
/usr/local/bin/restic backup <arquivo.dump> --tag <produto> --tag postgres
```

**7. Verificar a recuperação**: `restic check --read-data`, `restic restore <snapshot> --target <pasta-temporaria>`, `cmp` do arquivo recuperado com o original e `pg_restore --list` no recuperado.

**8. Restaurar em um banco de teste** (nunca sobre o de produção):

```bash
docker exec <CONTEINER> sh -c 'createdb -U "${POSTGRES_USER:-postgres}" -T template0 "$1"' sh <BANCO_TESTE>
docker exec -i <CONTEINER> sh -c 'pg_restore -U "${POSTGRES_USER:-postgres}" --exit-on-error --single-transaction --no-owner --no-privileges -d "$1"' sh <BANCO_TESTE> < <arquivo.dump>
```

Conferir a contagem de tabelas por schema. Restauração sem erro; autenticação e regras de negócio não foram testadas.

**9. Script operacional** (`/usr/local/sbin/<produto>-backup`, modo 700): lock com `flock`, dump em arquivo `.partial`, verificação do índice, `mv` para o nome final, `restic backup`, `restic forget --prune` com a retenção, `restic check` e a chamada do heartbeat **somente no fim**, depois de tudo ter dado certo.

**10. Serviço e timer do systemd**: `Type=oneshot`, `After=docker.service network-online.target`; timer com `OnCalendar=*-*-* 00,06,12,18:00:00 America/Sao_Paulo`, `Persistent=true` e `RandomizedDelaySec=5m`. Validar com `systemd-analyze calendar` antes de habilitar. `Persistent=true` executa **uma** recuperação se um horário foi perdido, não cada intervalo perdido.

**11. Retenção**: simulada com `--dry-run` antes de aplicar.

```bash
restic forget --tag <produto>,postgres --group-by host --keep-within 7d --keep-weekly 4 --keep-monthly 3 --prune
```

**12. Heartbeat**: monitor com intervalo de 6 horas e tolerância de 30 minutos, alerta por e-mail testado com "Send test alert". Guardar a URL em arquivo 600.

## Lições registradas

- **Um token apareceu em uma imagem** durante a configuração: foi revogado e substituído. Nunca exiba credenciais em capturas de tela.
- **A URL do heartbeat copiada como link Markdown** (`[texto](url)`) fez o `curl` falhar com `bad range in URL` (código de saída 3). Use a URL pura.
- **A URL também apareceu em um log compartilhado**: ao compartilhar `journalctl`, oculte URLs e tokens, e regenere o que vazou.
- **`install -m 600 /dev/null arquivo` só na criação**: repetir sobre um arquivo preenchido o esvazia. Para editar, use o editor.
- **Não aplique expiração do R2** ao repositório Restic: a ferramenta gerencia objetos compartilhados e uma exclusão externa corrompe os backups.
- **O dump não inclui roles** do cluster; a recuperação deles precisa estar documentada.
- O sinal de sucesso depende do script inteiro: se o `curl` do heartbeat falhar, o serviço termina com erro mesmo com o backup já salvo.

## Pendências desse processo

- [ ] Confirmar a primeira execução automática disparada pelo timer.
- [ ] Agendar `restic check --read-data` periódico e teste de restauração recorrente.
- [ ] Documentar roles/globals e a proteção dos anexos.
- [ ] Limpar o banco e os arquivos de teste restaurados.
- [ ] Confirmar a regeneração da URL do heartbeat exposta.

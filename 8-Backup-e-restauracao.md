# 8. Backup e restauração

> Backup que nunca foi restaurado não conta como backup. Faça a restauração de teste uma vez por banco.

Esta página é a **abordagem escolhida**. Ela vale para qualquer banco PostgreSQL em contêiner, em qualquer servidor com o repositório clonado, cada banco com a **sua agenda** e a **sua retenção**. O processo manual que originou esta abordagem está em [Backup: processo em produção](Backup-processo-em-producao); para adotar estes scripts sobre um backup que já roda, veja [Migrar um backup existente](Migrar-um-backup-existente).

## Abordagem

```
timer do systemd ─► backup-run.sh <nome>
   1. pg_dump -Fc dentro do contêiner      (consistente, com o banco ligado)
   2. pg_restore --list                    (o dump precisa ser legível antes de publicar)
   3. restic backup ─► Cloudflare R2       (criptografado e deduplicado)
   4. restic forget --prune                (retenção segura)
   5. restic check                         (estrutura do repositório)
   6. heartbeat                            (sem este sinal, o monitor avisa)
```

| Decisão | Por quê |
|---|---|
| **Dump lógico (`pg_dump -Fc`)**, não cópia do volume | Copiar o diretório de dados com o banco ligado gera backup inconsistente. O dump é consistente e restaurável em outra versão do PostgreSQL. |
| **Restic** em vez de enviar o arquivo cru | Criptografa (o bucket nunca vê dados em claro), deduplica (6 em 6 horas custa pouco) e entende retenção. |
| **Retenção pelo próprio Restic** | Os objetos são compartilhados entre snapshots. **Nunca** aplique expiração automática do R2 sobre o repositório: pode corromper todos os backups. |
| **R2 privado, token restrito ao bucket** | Se o token vazar, só os backups ficam expostos (e ainda criptografados). |
| **Timer do systemd** com `Persistent=true` | Recupera um horário perdido com o servidor desligado e permite agenda diferente por banco. |
| **Heartbeat obrigatório** | Backup que para de rodar em silêncio é o pior caso. O monitor externo avisa pela **ausência** do sinal, mesmo se o servidor morrer. |
| **Restauração só em banco novo** | Nunca se restaura por cima da produção; valida-se o banco novo e só então se troca. |

Perda potencial = intervalo da agenda (6 horas ≈ até 6 horas de dados), e só enquanto os backups concluírem. Não há recuperação para um instante específico (isso exigiria arquivamento de WAL).

## 8.1 Pré-requisitos (uma vez por servidor)

**Restic recente.** O pacote do Ubuntu costuma ser antigo; atualize e use sempre o caminho absoluto:

```bash
sudo apt-get install -y restic
sudo install -m 755 /usr/bin/restic /usr/local/bin/restic
sudo /usr/local/bin/restic self-update
/usr/local/bin/restic version
```

**Token do R2**, no painel da Cloudflare: bucket privado (sem URL pública de desenvolvimento e sem domínio), token com `Object Read & Write` **restrito a esse bucket**. Guarde Access Key ID, Secret Access Key e o endpoint S3. O "Token value" não é usado.

**Credenciais no servidor** (a pasta fica fora do repositório):

```bash
sudo install -d -m 700 /etc/infra-backup
sudo install -m 600 /dev/null /etc/infra-backup/r2.env     # só na criação: repetir esvazia o arquivo
sudo cp /srv/infra-vps/platform/backup/r2.env.example /etc/infra-backup/r2.env
sudo nano /etc/infra-backup/r2.env                         # preencha no editor; nunca cole em chat
```

**Monitor de heartbeat** (por exemplo Better Stack): um monitor por banco, intervalo igual à agenda, tolerância de alguns minutos, alerta por e-mail. Guarde a URL **pura** (sem colchetes ou parênteses) por alvo:

```bash
sudo cp /srv/infra-vps/platform/backup/heartbeat.env.example /etc/infra-backup/<nome>.heartbeat.env
sudo chmod 600 /etc/infra-backup/<nome>.heartbeat.env
sudo nano /etc/infra-backup/<nome>.heartbeat.env
```

Se a URL aparecer em log ou imagem, **gere outra** e atualize o arquivo.

## 8.2 Cadastrar um banco em `backups.list`

Um alvo por linha: `nome | contêiner | porta | admin | banco | agenda | retenção`.

```
<produto> | platform-postgres | 4130 | - | <produto> | *-*-* 03:00:00 America/Sao_Paulo          | 14d/4/3
meu-banco | <CONTEINER>       | 5432 | - | meu_banco | *-*-* 00,06,12,18:00:00 America/Sao_Paulo | 7d/4/3
```

- **agenda** é um `OnCalendar` do systemd: `hourly`, `*-*-* 03:00:00 America/Sao_Paulo`, a cada 6 horas com `00,06,12,18`. Valide com `systemd-analyze calendar '<agenda>'`. Informe o fuso: o servidor pode estar em outro.
- **retenção** `7d/4/3`: tudo dos últimos 7 dias + 4 semanais + 3 mensais. As regras se combinam, não se somam.
- **admin** `-` usa o `POSTGRES_USER` do próprio contêiner.
- O arquivo não tem segredos e vai para o Git. Serve a servidores com nomes de contêiner diferentes.

## 8.3 Inicializar, testar e agendar

```bash
sudo scripts/backup-init.sh <produto>        # pede a senha de criptografia (sem eco) e cria o repositório
sudo scripts/backup-run.sh <produto>         # primeiro backup manual; deve terminar com "concluído"
sudo scripts/backup-systemd.sh           # mostra as unidades que serão instaladas
sudo scripts/backup-systemd.sh --apply   # grava, habilita os timers e lista as próximas execuções
```

A senha de criptografia também vai para o gerenciador de senhas: **sem ela os backups não abrem**.

**Verificação:**

```bash
systemctl list-timers --all 'infra-backup-*'
sudo systemctl start infra-backup-<produto>.service
systemctl show infra-backup-<produto>.service -p Result -p ExecMainStatus     # Result=success, ExecMainStatus=0
journalctl -u infra-backup-<produto>.service -n 40 --no-pager                 # revise e oculte URLs/tokens antes de compartilhar
```

Sem o arquivo `<nome>.heartbeat.env`, o `backup-run.sh` salva a cópia e **termina em erro** (`falta …heartbeat.env`). Crie-o antes do primeiro backup. Para ver os snapshots e o próximo horário do timer, a qualquer momento: `sudo scripts/backup-status.sh <produto>`.

O painel do heartbeat deve mostrar o sinal recebido, e um "alerta de teste" deve chegar ao e-mail.

## 8.4 Restauração de teste

Restaura em um banco **novo** (o script se recusa a usar o banco de produção ou um que já exista):

```bash
sudo scripts/backup-restore.sh <produto> latest teste_restore
# nesta receita: CONTEINER=platform-postgres, PORTA=4130, USUARIO-ADMIN=o do .env da página 6
docker exec <CONTEINER> psql -p <PORTA> -U <USUARIO-ADMIN> -d teste_restore -c '\dt'
docker exec <CONTEINER> dropdb -p <PORTA> -U <USUARIO-ADMIN> teste_restore
```

Owners e grants são omitidos de propósito (`--no-owner --no-privileges`). **Verificação:** tabelas e contagem de linhas batem. Autenticação da aplicação e regras de negócio não são testadas por isso: teste a aplicação contra o banco restaurado em um ambiente separado.

## 8.5 Em um desastre

1. Suba o PostgreSQL novo (páginas 5 e 6), instale o Restic e crie `/etc/infra-backup/r2.env` e `<nome>.password` (a senha do gerenciador).
2. Cadastre o alvo em `backups.list` e restaure: `scripts/backup-restore.sh <nome> latest <banco>`.
3. Recrie os **roles** e permissões (o dump não os inclui) e aponte a aplicação para o banco restaurado.
4. Valide antes de religar o tráfego.

## O que o backup NÃO cobre

- **Roles e configurações globais do cluster** (`pg_dumpall --globals-only`): documente a recriação.
- **Anexos e arquivos** fora do banco (por exemplo no próprio R2): o dump guarda só as referências.
- **Recuperação para um instante exato** (point-in-time): exige WAL.

## Pendências recomendadas

- [ ] Agendar `restic check --read-data` periódico e um teste de restauração recorrente.
- [ ] Observar a primeira execução disparada pelo timer (não só a manual).
- [ ] Alerta de falha imediata, além da ausência do heartbeat.
- [ ] Documentar recuperação de roles e proteção dos anexos.

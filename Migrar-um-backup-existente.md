# Migrar um backup existente para o infra-vps

Como passar um backup Restic que **já roda** (script e timer manuais) para os scripts `backup-*` do repositório, **mantendo o repositório e todos os snapshots que já estão no R2**. Nada é recriado: o novo mecanismo passa a escrever no mesmo repositório.

Termos: `<PRODUTO>` é o nome do alvo em `backups.list`; `<CAMINHO-NO-BUCKET>` é o prefixo do repositório Restic atual (por exemplo `shared/postgres`); `<DIR-ANTIGO>` é a pasta de segredos do script antigo (por exemplo `/etc/<produto>-backup`).

## Como o novo mecanismo encaixa no repositório antigo

| Item | Antigo | Novo | Compatível? |
|---|---|---|---|
| Repositório Restic | `s3:<endpoint>/<bucket>/<caminho>` | o mesmo, via `REPO_PATH` | **sim** |
| Senha de criptografia | arquivo do script antigo | a mesma senha, em `/etc/infra-backup/<produto>.password` | **sim** (precisa ser a mesma) |
| Tags dos snapshots | `<produto>`, `postgres` e talvez uma extra | filtra por `<produto>,postgres` (todas as listadas) | **sim**: snapshots antigos entram na retenção |
| Caminho do dump | nome antigo | `/var/backups/infra/<produto>/<banco>-full.dump` | diferente, **sem problema**: o agrupamento é por host e o conteúdo repetido é deduplicado |
| Retenção | `forget` no script | `forget` no script novo, mesma política em `backups.list` | **sim** |
| Heartbeat | arquivo do script antigo | `/etc/infra-backup/<produto>.heartbeat.env` | **sim** (o mesmo monitor) |

## Passo a passo

Execute no servidor onde o backup acontece. **Não pare o timer antigo até o passo 6.**

### 1. Clonar a receita

```bash
sudo mkdir -p /srv && sudo chown "$USER":"$USER" /srv
git clone https://github.com/Trinket-OS-BR/infra-vps.git /srv/infra-vps
```

### 2. Copiar os segredos para o novo local (nada é digitado de novo)

```bash
sudo install -d -m 700 /etc/infra-backup
sudo install -m 600 <DIR-ANTIGO>/r2.env              /etc/infra-backup/r2.env
sudo install -m 600 <DIR-ANTIGO>/restic-password     /etc/infra-backup/<PRODUTO>.password
sudo install -m 600 <DIR-ANTIGO>/heartbeat.env       /etc/infra-backup/<PRODUTO>.heartbeat.env
```

O novo `r2.env` precisa também do nome do bucket (o script antigo o escrevia no caminho). Acrescente, pelo editor, sem colar valores em chat:

```bash
sudo nano /etc/infra-backup/r2.env      # acrescente a linha: R2_BUCKET=<NOME-DO-BUCKET>
```

Aponte o alvo para o repositório que já existe:

```bash
echo "REPO_PATH=<CAMINHO-NO-BUCKET>" | sudo tee /etc/infra-backup/<PRODUTO>.env >/dev/null
sudo chmod 600 /etc/infra-backup/<PRODUTO>.env
```

### 3. Cadastrar o alvo em `backups.list`

Uma linha, com a **mesma agenda e retenção** que o script antigo usa (a agenda deve coincidir com a do monitor de heartbeat):

```
<PRODUTO> | <CONTEINER> | 5432 | - | <BANCO> | *-*-* 00,06,12,18:00:00 America/Sao_Paulo | 7d/4/3
```

Commit no repositório (na sua máquina) e `git pull` aqui, ou edite a cópia local para o teste.

### 4. Conferir que o repositório antigo abre (só leitura)

```bash
cd /srv/infra-vps
sudo scripts/backup-status.sh <PRODUTO>
```

**Verificação:** a lista mostra os snapshots antigos. Se pedir senha ou falhar a conexão, o `r2.env`, a senha ou o `REPO_PATH` estão errados. **Pare aqui** e corrija: nada foi alterado ainda.

### 5. Primeira execução do script novo, à mão

```bash
sudo scripts/backup-run.sh <PRODUTO>
sudo scripts/backup-status.sh <PRODUTO>
```

**Verificação:** termina com `backup concluído`, o painel do heartbeat registra o sinal e a lista agora tem os snapshots antigos **e** um novo, de outro caminho. A retenção só remove o que já estava fora da política.

### 6. Trocar o agendamento (sem executar os dois ao mesmo tempo)

```bash
sudo systemctl disable --now <PRODUTO>-backup.timer          # timer antigo (use o nome real da unidade)
sudo scripts/backup-systemd.sh --apply                       # instala o timer novo
systemctl list-timers --all 'infra-backup-*'
```

**Não apague** o script e as unidades antigos agora: eles são o caminho de volta.

### 7. Provar a restauração com o mecanismo novo

```bash
sudo scripts/backup-restore.sh <PRODUTO> latest <PRODUTO>_restore_test
docker exec <CONTEINER> psql -U <USUARIO-ADMIN> -d <PRODUTO>_restore_test -c '\dt'
docker exec <CONTEINER> dropdb -U <USUARIO-ADMIN> <PRODUTO>_restore_test
```

### 8. Observar o timer e só depois limpar

- Espere **duas execuções automáticas** e confira `systemctl show infra-backup-<PRODUTO>.service -p Result` e o painel do heartbeat.
- Depois de uma semana estável: remova as unidades e o script antigos e arquive a pasta de segredos antiga. Até lá, não.

## Voltar atrás

```bash
sudo systemctl disable --now infra-backup-<PRODUTO>.timer
sudo systemctl enable --now <PRODUTO>-backup.timer
```

O repositório Restic é o mesmo nos dois, então nenhum snapshot se perde em nenhum dos sentidos.

## Armadilhas

- **Senha diferente da original:** o Restic recusa abrir o repositório. Use exatamente o arquivo de senha antigo.
- **Dois timers ativos:** duas execuções concorrentes gravam no mesmo repositório. O `flock` de cada script não protege contra o outro; desative o antigo no passo 6.
- **Fuso:** a agenda leva o fuso explícito; o servidor pode estar em outro.
- **URL do heartbeat:** só a URL pura. Se aparecer em log ou imagem, gere outra.
- **Não aplique expiração do R2** ao repositório Restic.

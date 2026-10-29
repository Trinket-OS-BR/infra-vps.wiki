# 5. Clonar a receita

A receita (o repositório) fica em `/srv/infra-vps`. Como o repositório é público, o clone é por HTTPS, sem chave.

```bash
sudo mkdir -p /srv && sudo chown deploy:deploy /srv
git clone https://github.com/Trinket-OS-BR/infra-vps.git /srv/infra-vps
cd /srv/infra-vps
ls scripts
```

**Verificação:** `ls scripts` lista `up.sh`, `validate.sh`, `bootstrap.sh` e os `postgres-*`.

## Atualizar depois

```bash
cd /srv/infra-vps && git pull && scripts/up.sh
```

## Se o repositório virar privado

Use uma **chave de deploy somente leitura**: gere na VPS com `ssh-keygen -t ed25519 -f ~/.ssh/infra_vps_deploy -N ""`, cole só a `.pub` em Settings, Deploy keys do repositório (sem escrita) e configure:

```bash
git config core.sshCommand "ssh -i ~/.ssh/infra_vps_deploy -o IdentitiesOnly=yes"
```

# 2. Acesso seguro por SSH

Objetivo: entrar só por **chave**, com um usuário comum (`deploy`), sem senha e sem login direto do root.

## 2.1 Gerar uma chave nova (no seu computador)

Já tem `id_ed25519`? Não sobrescreva: use outro nome com `-f`. Se perguntar `Overwrite (y/n)?`, responda **n**.

```bash
ssh-keygen -t ed25519 -C "vps-infra" -f ~/.ssh/vps_infra
```

Defina uma passphrase. `vps_infra` é a chave privada (nunca compartilhe); a `.pub` é a pública e vai para o servidor.

## 2.2 Instalar a chave pública

```bash
cat ~/.ssh/vps_infra.pub | ssh root@<IP-DA-VPS> "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

Na primeira conexão, `yes` confirma a impressão digital; depois, a senha do root. Alternativa: o painel do provedor, em Chaves SSH.

## 2.3 Atalho no `~/.ssh/config` (no seu computador)

```bash
cat >> ~/.ssh/config <<'CFG'
Host vps
    HostName <IP-DA-VPS>
    User root
    IdentityFile ~/.ssh/vps_infra
    IdentitiesOnly yes
CFG
ssh vps
```

`Could not resolve hostname`? O bloco `Host` não está no arquivo, ou o arquivo tem outro nome (`config.txt`). Confira com `ls ~/.ssh && cat ~/.ssh/config`: o nome é exatamente `config`.

## 2.4 Criar o usuário `deploy`

Rode **um comando por vez**: o `adduser` é interativo e consome as linhas coladas como respostas.

```bash
adduser deploy
usermod -aG sudo deploy
usermod -aG docker deploy
rsync --archive --chown=deploy:deploy ~/.ssh /home/deploy
```

O `usermod -aG docker` só funciona depois que o Docker existe (página 4), pois é ele que cria o grupo `docker`. Se falhar agora, siga em frente e repita o comando ao fim da página 4; o grupo só vale numa sessão nova.

Em outro terminal, teste antes de continuar:

```bash
ssh -i ~/.ssh/vps_infra deploy@<IP-DA-VPS>
sudo whoami      # deve responder: root
```

## 2.5 Desligar senha e login do root

No Ubuntu, os arquivos de `/etc/ssh/sshd_config.d/` são lidos antes do `sshd_config` e **a primeira ocorrência vale**. O arquivo do provedor (`50-cloud-init.conf`) pode manter `PasswordAuthentication yes`; por isso o nosso começa com `00-`:

```bash
sudo tee /etc/ssh/sshd_config.d/00-hardening.conf <<'CFG'
PasswordAuthentication no
PermitRootLogin no
KbdInteractiveAuthentication no
CFG
sudo sshd -t && sudo sshd -T | grep -E "passwordauthentication|permitrootlogin|kbdinteractiveauthentication"
sudo systemctl restart ssh
```

Depois, no **seu computador** (não na VPS), troque o usuário do atalho:

```bash
sed -i 's/User root/User deploy/' ~/.ssh/config
```

**Verificação** (mantenha a sessão antiga aberta enquanto testa):

| Teste | Resultado esperado |
|---|---|
| `ssh vps` | entra como `deploy` |
| `ssh -o PubkeyAuthentication=no deploy@<IP-DA-VPS>` | `Permission denied (publickey)` |
| `ssh -i ~/.ssh/vps_infra root@<IP-DA-VPS>` | `Permission denied (publickey)` |

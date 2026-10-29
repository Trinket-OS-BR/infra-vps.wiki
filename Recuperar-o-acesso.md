# Recuperar o acesso

O **console web do provedor** (painel da VPS, Terminal) entra por fora do SSH e do firewall, então funciona mesmo com IP banido. Nele se entra com usuário e senha (`PermitRootLogin no` vale só para SSH).

| Situação | O que fazer |
|---|---|
| IP banido pelo fail2ban | `sudo fail2ban-client set sshd unbanip <SEU-IP>` (ou `sudo fail2ban-client unban --all`). O banimento padrão expira em 10 minutos; trocar de rede também resolve. |
| Esqueceu a senha do `deploy` ou do root | Redefina pelo painel do provedor e use o console. |
| Perdeu a chave privada | Gere outra e adicione no painel do provedor, em Chaves SSH, ou no `authorized_keys` pelo console. |
| Firewall trancou o SSH | No console: `sudo ufw allow OpenSSH` ou `sudo ufw disable`. |

O fail2ban só conta falhas reais de login SSH (chave errada, usuário errado, muitas chaves oferecidas). Opcional, em `/etc/fail2ban/jail.d/local.conf`: `maxretry = 5`, `bantime = 1h` e `ignoreip` (só útil com IP fixo).

Guarde as senhas do root e do `deploy` no gerenciador, mesmo sem uso diário.

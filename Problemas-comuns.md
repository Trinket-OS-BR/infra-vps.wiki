# Problemas comuns

| Sintoma | Causa | Solução |
|---|---|---|
| `Saving key ":USERPROFILE\..." failed` | sintaxe do PowerShell no Git Bash | usar `~/.ssh/...` |
| `Could not resolve hostname vps` | bloco `Host` ausente ou arquivo com outro nome | `cat ~/.ssh/config`; o nome é `config` |
| `adduser` consumiu os outros comandos | colou vários comandos de uma vez | rodar **um por vez** |
| `sed: can't read ...ssh/config` | rodou na VPS, mas o arquivo está no seu computador | rodar no Git Bash local |
| `sed` não reconhecido | rodou no PowerShell | usar o Git Bash |
| Senha ainda aceita no SSH | `50-cloud-init.conf` vence o `sshd_config` | usar o prefixo `00-` em `sshd_config.d/` |
| Porta aberta apesar do UFW | o Docker ignora o UFW | não publicar portas; usar rede interna e proxy |
| `permission denied` em `docker ps` | grupo `docker` ainda não aplicado | sair e entrar de novo no SSH |
| `up.sh`: "falta .env" | segredo não criado | passo 6.1 |
| `platform-postgres NÃO ficou healthy` | senha ou volume inconsistente | `docker logs platform-postgres` |

## Segredo apareceu em um relatório ou log

Vale para qualquer inventário ou script que imprima variáveis de ambiente: antes de compartilhar, rode `grep -nE 'PRIVATE KEY|BEGIN |END ' arquivo`. Um segredo exposto **é rotacionado** por quem o administra; apagar o arquivo não basta.

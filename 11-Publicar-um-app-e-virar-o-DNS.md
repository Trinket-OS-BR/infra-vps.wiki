# 11. Publicar um app e virar o DNS

Roteiro para tirar um app de um servidor antigo e colocá-lo na VPS nova **sem perder dados**. Vale para qualquer produto: troque `<produto>`, `<DOMINIO>` e `<IP-DA-VPS>`.

## Antes de começar

| Item | Como conferir |
|---|---|
| App no ar na VPS nova, *healthy* | `docker ps --filter name=<produto>-web-production` |
| Proxy no ar, *healthy* | `docker ps --filter name=platform-proxy` ([página 10](10-Proxy-e-HTTPS)) |
| Proxy alcança o app | `docker exec platform-proxy wget -qO- http://<produto>-web-production:<porta>/api/health` |
| Portas 80/443 liberadas | firewall do servidor e do provedor |
| Backup recente do banco antigo | arquivo `pg_dump -Fc` verificado com `pg_restore --list` |
| Registro do domínio anotado | valor atual do DNS, para o caso de voltar atrás |

## Ordem da virada

A janela de indisponibilidade é de poucos minutos. O que importa é a **ordem**: o banco antigo não pode receber escrita depois do dump final.

1. **Pare o app antigo** (ou ponha em manutenção). A partir daqui, ninguém grava no banco antigo.
2. **Dump final** do banco antigo. Verifique com `pg_restore --list`.
3. **Pare o app novo**, recrie o banco do produto na VPS nova e restaure o dump:

   ```bash
   docker stop <produto>-web-production
   ```

   Depois apague e recrie o banco (`scripts/postgres-create-db.sh` para um banco novo, ou `DROP DATABASE` + `CREATE DATABASE ... OWNER <produto>` para refazer) e restaure com `pg_restore --no-owner --role=<produto>`. Confira a contagem de linhas das tabelas principais contra o banco antigo.
4. **Suba o app novo**: `docker start <produto>-web-production` e espere o *healthy*.
5. **Troque o registro DNS** para `<IP-DA-VPS>` (registro A do domínio). Com o proxy do Cloudflare ligado, a troca vale em segundos.
6. **Peça o certificado agora**: o Caddy tentou antes da virada e entrou em espera. Force uma nova tentativa:

   ```bash
   docker restart platform-proxy
   docker logs -f platform-proxy      # procure "certificate obtained successfully"
   ```

7. **Cloudflare → SSL/TLS → Full (strict)**, se ainda não estiver.
8. **Teste de verdade**: abra o domínio no navegador, entre na área administrativa, envie uma imagem e confira que ela aparece.
9. **Ligue o smoke test** do pipeline (variável `<PRODUTO>_SMOKE_ENABLED=true`) para que cada deploy teste a URL pública.

## Se algo der errado: voltar atrás

Enquanto o servidor antigo e o banco antigo estiverem intactos, voltar é só **devolver o registro DNS ao valor anotado** e religar o app antigo. Por isso, **não apague nada do servidor antigo** no mesmo dia.

## Depois de estável (alguns dias)

- Revogue as credenciais antigas (token do armazenamento de objetos, senha do banco antigo) e feche a porta do banco no servidor antigo.
- Apague o workflow de deploy do servidor antigo.
- Configure o backup do banco novo ([página 8](8-Backup-e-restauracao)) e teste uma restauração.
- Desligue o servidor antigo só depois de pelo menos uma restauração de teste bem-sucedida.

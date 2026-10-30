# 11. Publicar um app e virar o DNS

Roteiro para tirar um app de um servidor antigo e colocá-lo na VPS nova **sem perder dados**. Vale para qualquer produto: troque `<produto>`, `<DOMINIO>` e `<IP-DA-VPS>`.

## Domínio novo, sem servidor antigo (primeira publicação)

Para quem monta tudo do zero, sem migração:

1. Na Cloudflare, adicione o domínio, anote os dois *nameservers* e troque-os no registrador. Copie antes os registros que o domínio já tinha (e-mail, site antigo), ou eles param. Espere o domínio ficar *ativo*.
2. Crie um registro `A` (nome do site, IP da VPS, **Proxied**).
3. Em **SSL/TLS**, use **Full (strict)**.
4. Ponha o bloco do site (ou a [página de teste](10-Proxy-e-HTTPS)) no `Caddyfile` e recarregue com `scripts/up.sh platform/proxy`. Procure `certificate obtained successfully` em `docker logs platform-proxy`.
5. Teste `https://<site>` no navegador.

Se a emissão falhar, ponha o registro em "somente DNS" (nuvem cinza) só durante a emissão. Erros comuns da Cloudflare: 525/526 (sem certificado válido na VPS ainda), 521 (proxy parado ou IP errado) e laço de redirecionamentos (modo *Flexible*).

## Migrar de um servidor antigo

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
6. **Peça o certificado agora.** Se os blocos já estavam no `Caddyfile`, o Caddy tentou antes da virada e entrou em espera; se estavam em `sites-disponiveis` (página 10.8), ligue-os agora com `scripts/proxy-site.sh enable <nome>`. Para forçar uma nova tentativa:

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

## Vários serviços do mesmo produto

Um produto costuma ter mais de um endereço (interface web, API, painel interno, documentação, plataforma de estudo). Troque **todos na mesma janela**: se a interface virar antes da API, ela passa a chamar a API antiga com a origem nova e a checagem de origem recusa. Ordem sugerida:

1. Conjunto de sites do produto pronto em `sites-disponiveis` (página 10.8), com os domínios no `.env` do proxy.
2. Entrada da API na rede `proxy` (até aqui ela só estava na `data`, sem saída para a internet); só então ligue e-mail, pagamentos e IA com as chaves reais.
3. `proxy-site.sh enable <nome>` e, em seguida, os registros A explícitos de todos os domínios (o registro curinga captura subdomínios não registrados).
4. Confira o health de cada domínio e o WebSocket da API. Depois ligue o smoke de cada repositório.

Serviços sem dados próprios (só chamam a API, ou só entregam arquivos) não entram na janela de congelamento do banco: só os que escrevem nele.


# 10. Proxy e HTTPS (Caddy)

O proxy é a **única porta de entrada** da VPS. Ele recebe as portas 80 e 443, emite e renova o certificado HTTPS sozinho e repassa cada domínio ao contêiner certo pela rede `proxy`. Nenhum app publica porta no host.

```
Internet ──► 80/443 ──► platform-proxy (Caddy) ──rede proxy──► <produto>-web-production:<porta interna>
```

## Por que Caddy

| | Caddy | Nginx |
|---|---|---|
| HTTPS | emite e renova sozinho (Let's Encrypt) | exige certbot e um timer de renovação |
| Domínio novo | um bloco de ~5 linhas | config, certificado e recarga |
| Defaults | TLS moderno, HTTP/3 e redirecionamento HTTP→HTTPS ligados | configurados à mão |
| Quando preferir o outro | regras avançadas (cache, limites por IP, balanceamento) ou certificado de origem do Cloudflare | |

Para poucos domínios, o Caddy tem menos peças para manter. Trocar por Nginx é possível: o contêiner também ficaria na rede `proxy` e seria o único a publicar portas.

## 10.1 Arquivos

| Arquivo | Para quê |
|---|---|
| `platform/proxy/compose.yaml` | o contêiner `platform-proxy` (limites, healthcheck, volumes de certificado) |
| `platform/proxy/Caddyfile` | um bloco por domínio, apontando para o contêiner do app |
| `platform/proxy/.env` | `ACME_EMAIL` e os domínios (fora do Git, modo 600) |

Os domínios **não ficam no Git**: o Caddyfile usa variáveis (`{$<NOME>_DOMAIN}`) lidas do `.env`.

## 10.2 Configurar

```bash
cd /srv/infra-vps
cp platform/proxy/.env.example platform/proxy/.env
nano platform/proxy/.env     # ACME_EMAIL e <NOME>_DOMAIN (digite aqui, nunca em chat)
chmod 600 platform/proxy/.env
```

## 10.3 Liberar as portas

O proxy publica 80/tcp, 443/tcp e 443/udp (HTTP/3). Libere no firewall do servidor **e**, se existir, no firewall do painel do provedor:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 443/udp
sudo ufw status
```

> O Docker ignora o UFW para portas publicadas (veja [Problemas comuns](Problemas-comuns)). Aqui é aceitável porque o proxy é o único serviço que publica portas e elas devem mesmo ser públicas.

## 10.4 Validar o Caddyfile e subir

Valide a sintaxe antes de subir (usa a mesma imagem do serviço):

```bash
docker run --rm --env-file platform/proxy/.env \
  -v "$PWD/platform/proxy/Caddyfile:/etc/caddy/Caddyfile:ro" \
  caddy:2-alpine caddy validate --config /etc/caddy/Caddyfile
```

```bash
scripts/up.sh platform/proxy
```

## 10.5 Verificação

```bash
docker ps --filter name=platform-proxy --format '{{.Names}}\t{{.Status}}\t{{.Ports}}'
```

Deve mostrar `healthy` e as portas 80 e 443. Confirme também que o proxy alcança o app pela rede interna:

```bash
docker exec platform-proxy wget -qO- http://<CONTEINER-DO-APP>:<PORTA>/api/health
```

Enquanto o DNS do domínio ainda apontar para outro servidor, o Caddy **não consegue emitir o certificado** e registra tentativas falhas. É esperado: ele tenta de novo sozinho. Veja [Publicar um app e virar o DNS](11-Publicar-um-app-e-virar-o-DNS).

## 10.6 Publicar outro domínio

1. Adicione `<NOME>_DOMAIN=...` ao `platform/proxy/.env`.
2. Acrescente um bloco ao `Caddyfile`:

```
{$<NOME>_DOMAIN} {
	encode zstd gzip
	reverse_proxy <contêiner>:<porta> {
		health_uri /api/health
		health_interval 30s
	}
}
```

3. Recarregue sem derrubar nada: `scripts/up.sh platform/proxy` (recria só se algo mudou).

## 10.7 Com o Cloudflare na frente (proxy ligado)

- O visitante fala HTTPS com o Cloudflare; o Cloudflare fala com o seu Caddy. Os **dois trechos precisam de HTTPS válido**.
- No painel do Cloudflare, em **SSL/TLS**, use o modo **Full (strict)**. Em *Flexible* haveria laço de redirecionamento; em *Full* sem *strict* o certificado de origem não é conferido.
- A emissão do certificado (desafio HTTP-01) funciona através do proxy do Cloudflare. Se não funcionar, ponha o registro DNS em **"somente DNS"** (nuvem cinza) só durante a emissão e volte a ligar o proxy depois.
- Atrás do Cloudflare, o Caddy enxerga o IP do Cloudflare e não o do visitante. O IP real vem no cabeçalho `CF-Connecting-IP`. Os intervalos de IP do Cloudflare mudam raramente e podem ser usados em `trusted_proxies` e no firewall (aceitar 80/443 só deles).
- Não apague o volume `platform-proxy-data`: ele guarda os certificados, e há limite de emissões por domínio.

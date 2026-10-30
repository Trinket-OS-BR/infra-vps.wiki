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

## Proxy e HTTPS

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| Caddy registra falha ao obter o certificado | o DNS do domínio ainda aponta para outro servidor, ou 80/443 estão bloqueadas | apontar o DNS, liberar as portas e `docker restart platform-proxy` |
| `502 Bad Gateway` | o contêiner do app caiu ou não está *healthy* | `docker ps`, `docker logs <produto>-web-production` |
| Cloudflare `521` | o proxy não responde nas portas 80/443 | `docker ps --filter name=platform-proxy`, firewall do provedor |
| Cloudflare `525` ou `526` | modo *Full (strict)* sem certificado válido na origem | esperar a emissão (`docker logs platform-proxy`) ou ver o desafio HTTP-01 |
| Laço de redirecionamento no navegador | Cloudflare em *Flexible* | SSL/TLS → **Full (strict)** |
| `caddy validate` falha | variável ausente no `.env` ou erro de sintaxe no Caddyfile | conferir `platform/proxy/.env` e rodar a validação de novo |

## Redis compartilhado

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| `NOPERM No permissions to access a key` | a chave não começa com `<produto>:` | prefixar todas as chaves do app |
| `NOPERM ... 'info' command` ao conectar | o cliente faz verificação de "pronto" com `INFO` | desligar essa verificação (`enableReadyCheck: false` no `ioredis`) |
| `NOPERM ... 'scan'` ou `'keys'` | a biblioteca lista chaves | usar o prefixo explícito ou outra estratégia de limpeza |
| `OOM command not allowed when used memory > 'maxmemory'` | memória cheia de chaves **sem TTL** | pôr TTL no cache, aumentar `maxmemory` ou mover dado durável para o PostgreSQL |
| `WRONGPASS` | senha trocada sem atualizar o app, ou usuário removido | conferir o arquivo do produto e `ACL USERS` |
| Contêiner reinicia no loop | senha do administrador com caracteres especiais ou `.env` ausente | gerar a senha com `openssl rand -hex 24` e conferir `platform/redis/.env` |

## RabbitMQ

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| `ACCESS_REFUSED` / `ERROR ... access to vhost` no CONNECT | vhost não informado: o relay tenta o `/` | configurar o vhost do produto (`setVirtualHost` no Spring; cabeçalho `host` no STOMP) |
| `ACCESS_REFUSED - Login was refused` | senha trocada sem atualizar o app, ou usuário removido | conferir o arquivo do produto e `rabbitmqctl list_users` |
| Produtores travam, alarme de memória | acima de 384 MB (`vm_memory_high_watermark`) por fila sem consumidor | achar a fila (`list_queues -p <vhost> name messages`), consumir ou limpar; definir TTL e tamanho máximo |
| Painel/API respondem 401 ou 403 para o usuário do produto | produto sem etiqueta `management` (é o padrão) | usar o administrador, ou `set_user_tags <produto> management` |
| Contêiner reinicia no loop | `.env` ausente ou senha do administrador com caracteres especiais | gerar com `openssl rand -hex 24` e conferir `platform/rabbitmq/.env` |
| `rabbitmq-create-vhost.sh` diz "já existe" | vhost ou usuário já criado | escolher outro nome, ou remover o antigo com `delete_user`/`delete_vhost` |

## Observabilidade (OpenObserve)

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| Contêiner cai com "password is too weak" | a senha do administrador não tem símbolo, maiúscula, minúscula e número | gerar com o prefixo `Aa1!` seguido de hex (seção 18.2) |
| `401 Unauthorized Access` ao enviar dados | endpoint, organização ou credencial trocados, ou usuário de outro produto | conferir `OTEL_EXPORTER_OTLP_ENDPOINT` e o cabeçalho no arquivo do produto |
| `Organization not found` ao criar usuário | a API usa o **identificador** da organização, não o nome | usar o `identifier` devolvido na criação |
| `Custom roles not allowed` | papéis personalizados não existem na edição de código aberto | usar o papel `admin` dentro da organização do produto |
| Healthcheck falha com a imagem padrão | a imagem padrão não tem `curl` | usar a variante `-debug` (como no compose) |
| Memória do contêiner perto de 1 GB | volume de ingestão ou consultas pesadas | reduzir a retenção, filtrar logs ruidosos na origem, subir o limite |

## DNS e certificado de um domínio novo

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| Erro 526/525 no domínio novo e o Caddy não emite o certificado; a validação cai em **outro site** | existe um registro **curinga** (`*.dominio`) apontando para outro servidor: um nome sem registro próprio "resolve" para ele, e o provedor de DNS parece configurado quando não está | criar o registro `A` do subdomínio, com o IP desta VPS e o mesmo modo de proxy dos outros; conferir com `curl -I http://<subdomínio>/.well-known/acme-challenge/x` (deve redirecionar para o próprio subdomínio) |
| Registro corrigido, mas o certificado continua sem sair | o Caddy está em espera depois de falhar | reiniciar o proxy (`docker restart platform-proxy`): a tentativa seguinte já usa o DNS novo (a recarga da configuração não bastou) |

## Alertas (OpenObserve)

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| O teste do destino funciona, mas a regra diz que o destino não existe | o botão de teste não grava o destino: faltou **Salvar** | salvar o formulário e conferir a lista de Destinos |
| O destino existe, mas a regra de outra organização não o enxerga | destinos, modelos e regras são **por organização** | criar o destino na mesma organização da regra (seletor do topo) |
| O Discord recusa a mensagem (400, código 50109 "invalid JSON") | corpo com `text` (formato do Slack), quebra de linha `
` no texto, ou campo do cartão com valor vazio | usar `content` ou `embeds` com tudo em `description`, separado por ` · `, sem `
` (ver seção 18.9) |
| A regra "sem dados" alarma à toa | o app não gera traces o tempo todo | só usar essa regra em app com tráfego constante (ex.: healthcheck chamando a rota de saúde) |
| A consulta de erro nunca acha nada | `http_status_code` é texto e foi comparado com número | comparar com `'500'`; conferir também `span_status` |

## Redis Insight: `Could not connect to platform-redis:4131`

O nome `platform-redis` só existe dentro da rede Docker da VPS. No computador, conecte em `127.0.0.1` pela porta do túnel SSH. Detalhes, usuário de leitura e script de túnel em [16.8](16-Redis-compartilhado#168-olhar-os-dados-com-o-redis-insight).

## API Spring: health `DOWN` (503) só por causa do Redis

O indicador padrão do Spring usa `INFO`, comando administrativo que a ACL do produto nega (`NOPERM ... 'info'`), então o deploy faz rollback mesmo com o Redis funcionando. Use um indicador por `PING` e desligue o padrão. Detalhes na [página 19](19-Migrar-uma-API-Spring-para-a-plataforma).

## Restore falha com `unrecognized configuration parameter "transaction_timeout"`

O `pg_dump` 17 grava `SET transaction_timeout`, que um PostgreSQL 16 não conhece. Filtre a linha no pipe (`grep -v '^SET transaction_timeout'`) antes de enviar ao `psql`.

## STOMP recusa a conexão do app (vhost)

Sem `setVirtualHost`, o relay do Spring tenta o vhost `/`, ao qual o usuário do produto não tem acesso. Informe o vhost do produto (ver [17.4](17-RabbitMQ-com-STOMP)).

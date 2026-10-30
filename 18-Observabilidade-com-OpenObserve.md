# 18. Observabilidade com OpenObserve

Um único painel para **logs, métricas e traces** de todos os produtos, recebendo dados por **OTLP** (o protocolo aberto do OpenTelemetry), **sem que um produto enxergue os dados do outro**. O isolamento é por **organização**: cada produto tem uma organização e um usuário que só existe nela.

> **Estado na referência: no ar.** A linha `platform/observability` do `services.list` está ativa. Em uma VPS nova, siga a seção 18.2 para ligar (e a 18.5 para o painel).

```
app A ──(OTLP, usuário a, organização a)──┐
app B ──(OTLP, usuário b, organização b)──┼──► platform-openobserve (redes `data` e `proxy`)
                                          │       painel + API + OTLP HTTP 4140 · OTLP gRPC 4141 (nenhuma publicada no host)
administrador (painel pelo proxy ou túnel SSH) ─┘
```

## 18.1 Por que esta ferramenta

| Critério | Situação |
|---|---|
| Consumo | um contêiner; cerca de 150–250 MB de memória em repouso (limite de 1 GB) |
| Cobertura | logs, métricas e traces na mesma interface, com busca, painéis e alertas |
| Entrada | OTLP padrão: trocar de ferramenta depois é só mudar o destino do coletor |
| Alternativas | Prometheus + Loki + Grafana (maduro, mais peças); SigNoz (APM completo, bem mais pesado por causa do ClickHouse) |

## 18.2 Ligar o serviço

```bash
cd /srv/infra-vps
git pull
cp platform/observability/.env.example platform/observability/.env
sed -i "s/^ZO_ROOT_USER_PASSWORD=.*/ZO_ROOT_USER_PASSWORD=Aa1"'!'"$(openssl rand -hex 16)/" platform/observability/.env
chmod 600 platform/observability/.env
# confira que a linha "platform/observability" de services.list não está comentada
scripts/up.sh platform/observability
scripts/observability-selftest.sh
```

A senha é gerada na VPS e nunca impressa. O OpenObserve **exige símbolo, maiúscula, minúscula e número**: o prefixo `Aa1!` garante isso. No terminal interativo do Bash, o `!$` dentro de aspas duplas é tratado como "último argumento do comando anterior" e vira outro texto antes de rodar; por isso o comando acima fecha as aspas em volta do `!`. Para ler a senha do administrador depois: `sed -n 's/^ZO_ROOT_USER_PASSWORD=//p' platform/observability/.env`, e limpe a tela com `clear`. O e-mail do administrador é o `ZO_ROOT_USER_EMAIL` do mesmo arquivo. O autoteste deve terminar com `TUDO ISOLADO`. Depois de ligar, **atualize o diagrama** ([página 15](15-Diagrama-da-plataforma)) se ele ainda indicar o serviço como "preparado, desligado".

A retenção global (`ZO_COMPACT_DATA_RETENTION_DAYS`, 14 dias por padrão) fica no `.env`; cada stream pode ter a sua pelo painel.

## 18.3 Criar a organização de um produto

```bash
scripts/observability-create-org.sh <produto> /srv/secrets/<produto>-observability.env
```

O arquivo (modo 600) contém as variáveis padrão do OpenTelemetry, prontas para o app:

```
OTEL_EXPORTER_OTLP_ENDPOINT=http://platform-openobserve:4140/api/<id-da-organização>
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_EXPORTER_OTLP_HEADERS=Authorization=Basic%20<credencial>
OBSERVABILITY_ORG=<id-da-organização>
OBSERVABILITY_USER=<produto>@ingest.invalid
OBSERVABILITY_PASSWORD=<senha>
```

**Não anexe ao `.env.production`:** o deploy reescreve esse arquivo a cada entrega e o que foi acrescentado à mão se perde. Como no Redis e no RabbitMQ ([página 16](16-Redis-compartilhado), passo 4), o arquivo fica em `/srv/secrets/<produto>-observability.env` e entra no `compose.yaml` do app por `env_file`, ao lado do `.env.production`. Defina também `OTEL_SERVICE_NAME=<produto>-<serviço>` e coloque o app na rede `data`.

## 18.4 Enviar dados dos apps

| Stack | Como |
|---|---|
| Java (Spring) | agente do OpenTelemetry via `JAVA_TOOL_OPTIONS=-javaagent:/caminho/opentelemetry-javaagent.jar`, sem mudar código; as variáveis `OTEL_*` acima bastam |
| Node (Next, Nest) | SDK do OpenTelemetry (ou `@vercel/otel` no Next) lendo as mesmas variáveis |
| Qualquer um | OTLP por HTTP/protobuf na porta 4140: `/v1/logs`, `/v1/metrics` e `/v1/traces` sob o endpoint da organização |

Defina `OTEL_SERVICE_NAME=<produto>-<serviço>` para os dados chegarem separados por serviço.

## 18.5 Painel

A porta 4140 **não** é publicada no host. Há dois caminhos:

- **Pelo proxy:** um bloco no Caddyfile com um domínio próprio (variável `<NOME>_DOMAIN` no `.env` do proxy), `reverse_proxy platform-openobserve:4140`. Passos: (1) na Cloudflare, crie o registro `A` do subdomínio apontando para o IP da VPS, com o proxy ligado (nuvem laranja); (2) no `.env` do proxy, `LOGS_DOMAIN=logs.<seu-dominio>`; (3) no `platform/proxy/Caddyfile`, um bloco `{$LOGS_DOMAIN}` com `encode zstd gzip` e `reverse_proxy platform-openobserve:4140` (com `health_uri /healthz`); (4) `scripts/up.sh platform/proxy` e confira nos logs a emissão do certificado. Crie antes o registro DNS do subdomínio: um registro curinga apontando para outro servidor faz a emissão do certificado falhar (ver Problemas comuns). Recomenda-se uma camada de acesso na frente (por exemplo, o controle de acesso do provedor de DNS), além do login do próprio painel.
- **Por túnel SSH:** o mesmo método da [página 13](13-Acessar-o-banco-pelo-DBeaver), apontando para o IP do contêiner na rede `data` e a porta 4140.

**Camada de acesso (recomendada).** Coloque o painel atrás de um controle de acesso do provedor de DNS/CDN, por exemplo o Zero Trust Access da Cloudflare (plano gratuito cobre até 50 usuários): aplicativo auto-hospedado no subdomínio do painel, política `Allow` com **só o seu e-mail** (nunca "todos") e login por código de uso único. O proxy do DNS precisa ficar ligado. Resultado: quem não passou pelo login recebe um redirecionamento para o provedor, e o painel só aparece depois; o login do OpenObserve vem em seguida. Os apps enviam dados pela rede interna, então não são afetados. Para testar: uma requisição sem sessão deve responder `302` para o provedor, não `200` nem `401`. Precaução (não verificada): confirme o certificado HTTPS do passo anterior **antes** de ligar o Zero Trust; se a renovação falhar depois, olhe a política, pois o desafio do Caddy pode estar caindo no login.

Entre com o administrador do `.env` para ver todas as organizações; o usuário de um produto vê só a organização dele.

## 18.6 Provar que está isolado

```bash
scripts/observability-selftest.sh
```

Cria duas organizações e usuários temporários e confirma: cada um envia para a própria organização (logs e OTLP); não escreve, não lê streams, não lista usuários e não cria usuários na do outro; não acessa a organização `default`; senha errada e ausência de credencial são recusadas. Os usuários são removidos no fim. As organizações `selftest_a` e `selftest_b` permanecem (a edição de código aberto não as apaga), vazias, e são reaproveitadas. Rode depois de qualquer mudança na imagem ou nos scripts.

## 18.7 Limites e cuidados

| Assunto | Situação |
|---|---|
| Imagem `-debug` | a imagem padrão não tem shell nem `curl`, então não permite healthcheck; a `-debug` (mais pesada, cerca de 800 MB) acrescenta só isso |
| Papéis | a edição de código aberto não aceita papéis personalizados: o usuário do produto é administrador **da própria organização** (pode criar usuários nela, não em outras) |
| Memória | limite de 1 GB; medir o consumo real depois de uma semana de dados e ajustar |
| Disco | os dados ficam no volume `platform-observability-data`; acompanhe o crescimento e a retenção |
| Backup | **não** coberto pelo Restic desta receita: telemetria é descartável por natureza. Painéis e alertas criados à mão se perdem com o volume (exporte-os se importarem) |
| Disponibilidade | monitoramento dentro da própria VPS não avisa quando a VPS cai: mantenha também uma checagem externa de URL |
| Troca de senha de um produto | remova o usuário no painel (ou pela API), crie de novo e atualize o arquivo do produto |

## 18.8 Verificação

```bash
docker ps --filter name=platform-openobserve --format '{{.Names}}\t{{.Status}}'
docker exec platform-openobserve curl -fsS http://localhost:4140/healthz
docker stats --no-stream platform-openobserve
```

Deve mostrar `healthy`, a resposta do `healthz` e o consumo de memória abaixo do limite.

## 18.9 Alertas (padrão)

Alertas, destinos e modelos pertencem a **uma organização**: crie-os na organização do produto (seletor no topo do painel), não na `default`. No painel, o caminho é o menu **Confiabilidade**: **Destinos de Notificação**, **Modelos de Destino** e **Todos os alertas**.

**Destino (Discord ou similar).** Tipo Discord, com a URL do webhook colada direto no formulário (nunca em chat, repositório ou log) e o botão de teste usado antes de salvar. Se o modelo for personalizado, o corpo precisa ser JSON com o campo `content`: o campo `text` (formato do Slack) é recusado pelo Discord. O botão de teste e o salvar são ações separadas: um teste bem-sucedido **não** grava o destino.

**Regras iniciais por produto** (stream `default` de traces, checagem a cada 5 minutos, silêncio de 30):

| Regra | Consulta (SQL) | Dispara quando |
|---|---|---|
| Erros nos traces | `SELECT service_name, count(*) AS c FROM "default" WHERE span_status = 'ERROR' OR http_status_code >= '500' GROUP BY service_name` (janela de 5 min) | a consulta devolve ao menos uma linha |
| Sem dados | `SELECT count(*) AS c FROM "default" HAVING count(*) < 1` (janela de 10 min) | a consulta devolve ao menos uma linha, isto é, nenhum trace chegou |

Pontos de cuidado:

- `http_status_code` é **texto** no stream de traces; compare com `'500'`, não com número.
- A regra "sem dados" só faz sentido se o app gera traces o tempo todo (por exemplo, o healthcheck do contêiner chamando a rota de saúde). Em app sem tráfego constante ela alarma à toa.
- Depois de criar uma regra, **prove a entrega** com uma regra temporária que sempre dispara (consulta `SELECT count(*) AS c FROM "default"`, frequência de 1 minuto) e apague-a em seguida.
- As regras podem ser criadas pelo painel ou pela API (`POST /api/v2/<organização>/alerts`), com as credenciais do administrador lidas de dentro do contêiner, sem passar por argumentos.
- O que ainda **não** dá para alertar sem um coletor de máquina: disco, memória e contêiner reiniciando.

### Mensagem amigável no Discord

O destino do tipo Discord aceita um **cartão** (`embeds`) em vez de texto simples: título com o nome do alerta, uma descrição em Markdown com status, organização/stream, valor e horário, um link para o painel e uma cor lateral. O modelo (Modelos de Destino, tipo Webhook, payload bruto) que funciona:

```json
{"embeds":[{"title":"🚨 {alert_name}",
  "description":"**Status:** {alert_status}  ·  **Onde:** {org_name} › {stream_name}  ·  **Valor:** {alert_agg_value} ({alert_operator} {alert_threshold})  ·  **Quando:** {alert_trigger_time_str}  ·  [Abrir no painel]({alert_url})",
  "color":15548997}]}
```

Regras que custaram um teste cada:

- **Sem `
` dentro do texto.** A quebra de linha escrita como `
` chega ao Discord como quebra real dentro de uma string JSON, e ele recusa a mensagem inteira (`400 ... invalid JSON`, código 50109). Separe os itens com ` · ` na mesma linha.
- **Tudo em um único campo de texto** (`description`): campos separados (`fields`) com valor vazio também são recusados, e `alert_agg_value` costuma vir vazio em regras SQL.
- Falha de formato **não posta nada** no canal: o servidor só registra `Error sending notification ... 400`. Procure essa linha no log quando uma mensagem não chegar.
- O OpenObserve bloqueia destinos em IP privado (proteção contra SSRF): não dá para capturar o corpo com um receptor dentro da rede interna. Para depurar, mude o modelo aos poucos e leia o log.

### Vários serviços numa organização

- **Erros:** uma única regra por organização, agrupada por `service_name`, cobre qualquer serviço novo que passe a enviar traces; o nome e a mensagem devem falar em "serviços", não em um serviço específico. A linha de detalhe (`{service_name}: {c} erro(s)`) diz quem errou.
- **Sem dados:** uma regra **por serviço** (o filtro é o `service_name` que o contêiner exporta em `OTEL_SERVICE_NAME`). Crie-a só depois de ligar a telemetria do serviço e confirmar que há traces; antes disso ela dispara sem parar.
- **Sem aplicação, sem alerta:** site estático (nginx) não gera traces; não crie "sem dados" para ele.
- **Conferir quem está enviando:** consulte os traces dos últimos minutos agrupados por `service_name` (`SELECT service_name, count(*) FROM "default" GROUP BY service_name`) antes de criar as regras.


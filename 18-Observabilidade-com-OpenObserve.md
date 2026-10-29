# 18. Observabilidade com OpenObserve

Um único painel para **logs, métricas e traces** de todos os produtos, recebendo dados por **OTLP** (o protocolo aberto do OpenTelemetry), **sem que um produto enxergue os dados do outro**. O isolamento é por **organização**: cada produto tem uma organização e um usuário que só existe nela.

> **Estado na receita: preparado e testado, mas desligado.** A linha `#platform/observability` do `services.list` está comentada. Siga a seção 18.2 para ligar.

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
sed -i "s/^ZO_ROOT_USER_PASSWORD=.*/ZO_ROOT_USER_PASSWORD=Aa1!$(openssl rand -hex 16)/" platform/observability/.env
chmod 600 platform/observability/.env
# descomente a linha "platform/observability" em services.list
scripts/up.sh platform/observability
scripts/observability-selftest.sh
```

A senha é gerada na VPS e nunca impressa. O OpenObserve **exige símbolo, maiúscula, minúscula e número**: o prefixo `Aa1!` garante isso. O autoteste deve terminar com `TUDO ISOLADO`. Depois de ligar, **atualize o diagrama** ([página 15](15-Diagrama-da-plataforma)): troque "preparado, desligado" por "no ar".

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

Acrescente o conteúdo ao `.env.production` do app e coloque o app na rede `data`.

## 18.4 Enviar dados dos apps

| Stack | Como |
|---|---|
| Java (Spring) | agente do OpenTelemetry via `JAVA_TOOL_OPTIONS=-javaagent:/caminho/opentelemetry-javaagent.jar`, sem mudar código; as variáveis `OTEL_*` acima bastam |
| Node (Next, Nest) | SDK do OpenTelemetry (ou `@vercel/otel` no Next) lendo as mesmas variáveis |
| Qualquer um | OTLP por HTTP/protobuf na porta 4140: `/v1/logs`, `/v1/metrics` e `/v1/traces` sob o endpoint da organização |

Defina `OTEL_SERVICE_NAME=<produto>-<serviço>` para os dados chegarem separados por serviço.

## 18.5 Painel

A porta 4140 **não** é publicada no host. Há dois caminhos:

- **Pelo proxy:** um bloco no Caddyfile com um domínio próprio (variável `<NOME>_DOMAIN` no `.env` do proxy), `reverse_proxy platform-openobserve:4140`. Crie antes o registro DNS do subdomínio: um registro curinga apontando para outro servidor faz a emissão do certificado falhar (ver Problemas comuns). Recomenda-se uma camada de acesso na frente (por exemplo, o controle de acesso do provedor de DNS), além do login do próprio painel.
- **Por túnel SSH:** o mesmo método da [página 13](13-Acessar-o-banco-pelo-DBeaver), apontando para o IP do contêiner na rede `data` e a porta 4140.

**Camada de acesso (recomendada).** Coloque o painel atrás de um controle de acesso do provedor de DNS/CDN, por exemplo o Zero Trust Access da Cloudflare (plano gratuito cobre até 50 usuários): aplicativo auto-hospedado no subdomínio do painel, política `Allow` com **só o seu e-mail** (nunca "todos") e login por código de uso único. O proxy do DNS precisa ficar ligado. Resultado: quem não passou pelo login recebe um redirecionamento para o provedor, e o painel só aparece depois; o login do OpenObserve vem em seguida. Os apps enviam dados pela rede interna, então não são afetados. Para testar: uma requisição sem sessão deve responder `302` para o provedor, não `200` nem `401`.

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

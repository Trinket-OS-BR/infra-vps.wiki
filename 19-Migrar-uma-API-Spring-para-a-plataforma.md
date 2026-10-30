# 19. Migrar uma API Spring para a plataforma

Receita para trazer uma API Java (Spring Boot) que já roda em produção para a VPS padronizada, **sem tocar na produção atual** e sem mexer no DNS até a virada. O exemplo usa PostgreSQL, Redis, RabbitMQ (relay STOMP) e OpenObserve.

```
produção atual ───────────────► continua intocada (o DNS ainda aponta para ela)
cópia dos dados ─► banco novo ─► API nova (só rede `data`, sem internet)
                                   │  validada por túnel, sem rota no proxy
CI (etapas) ─────► imagem no GHCR ─┘  deploy com rollback automático
```

## 19.1 O que mudar no código (e por quê)

| Ponto | Mudança | Motivo |
|---|---|---|
| **Prefixo das chaves do Redis** | um `StringRedisTemplate` com serializador de chave que antepõe `<produto>:` (variável `REDIS_KEY_PREFIX`; vazia = como antes) | a ACL do produto só alcança `~<produto>:*`; um serializador cobre todas as chaves do app, inclusive as passadas a scripts Lua, sem editar cada uso |
| **Banco numerado do Redis** | não usar `SELECT`/`REDIS_DATABASE` | o isolamento é por prefixo; `select` é bloqueado pela ACL |
| **Usuário ACL** | aceitar `REDIS_USERNAME` | o Redis compartilhado não tem usuário padrão |
| **Saúde do Redis** | indicador próprio por `PING`, desligando o do Spring (`management.health.redis.enabled=false`) | o indicador padrão usa `INFO`, comando administrativo negado ao usuário do produto: o health fica `DOWN` (503) e o deploy faz rollback |
| **Vhost do relay STOMP** | `setVirtualHost(<vhost>)` e `spring.rabbitmq.virtual-host` | sem isso o relay tenta o vhost `/`, ao qual o produto não tem acesso |
| **Endereços antigos nos padrões** | trocar IPs de servidores antigos por `localhost` e portas padrão em `application.yaml` | nenhum padrão deve apontar para a infraestrutura anterior; o ambiente define tudo |
| **Porta** | `SERVER_PORT` da faixa da plataforma e `EXPOSE` coerente | a porta interna vem de [padrões](9-Padroes-da-plataforma) |
| **Telemetria** | agente OpenTelemetry na imagem, ativado só por `JAVA_TOOL_OPTIONS=-javaagent:...` e variáveis `OTEL_*` | sem endpoint de telemetria o app continua igual |

Cada mudança ganha teste: o serializador (prefixo, vazio, nulo, chave sem prefixo na leitura) e o indicador de saúde (PONG, resposta inesperada, falha de conexão).

## 19.2 Recursos do produto na plataforma

Um comando por serviço, todos gravando as credenciais em `/srv/secrets` (modo 600) sem imprimir:

```bash
scripts/postgres-create-db.sh       <produto> /srv/secrets/<produto>-db.env
scripts/redis-create-user.sh        <produto> /srv/secrets/<produto>-redis.env
scripts/rabbitmq-create-vhost.sh    <produto> /srv/secrets/<produto>-rabbitmq.env
scripts/observability-create-org.sh <produto> /srv/secrets/<produto>-observability.env
```

## 19.3 Duas camadas de variáveis

| Camada | Onde fica | Quem grava |
|---|---|---|
| **Infraestrutura** (banco, Redis, RabbitMQ, OpenTelemetry) | `/srv/secrets/<produto>-api-infra.env` | um script **na VPS** (`make-infra-env.sh`) lê os arquivos da seção 19.2 e monta os nomes que o app espera. Nunca passa pelo GitHub |
| **Produto** (segredo de JWT, chaves de IA, e-mail, armazenamento) | `.env.production` da pasta do app | o deploy, a partir de **um** secret do repositório |

O `compose.yaml` lê os dois (`env_file`). Rodar o script de novo regenera o arquivo de infraestrutura quando uma senha muda. Consequência útil: trocar a senha do banco não exige mexer em secret do GitHub.

## 19.4 Validar com cópia dos dados, sem risco

1. Suba a API **só na rede `data`**. Sem a rede `proxy` ela não tem saída para a internet: a cópia dos dados reais **não consegue** enviar e-mail, webhook nem chamar IA. É a salvaguarda mais forte; as chaves de e-mail ficam desligadas também, por configuração.
2. Copie o schema da produção direto de um servidor ao outro, sem gravar arquivo: `pg_dump --schema=<schema> --no-owner --no-privileges` no servidor antigo, enviado ao `psql` do banco do produto no novo.
3. Se o `pg_dump` for mais novo que o servidor de destino, a linha `SET transaction_timeout` (PostgreSQL 17) faz o restore falhar com `unrecognized configuration parameter`. Remova-a no meio do pipe com `grep -v '^SET transaction_timeout'`.

   Exemplo (nomes ilustrativos; ainda não executado numa VPS limpa):

   ```bash
   ssh <alias-antigo> "pg_dump --schema=<schema> --no-owner --no-privileges <banco>" \
     | grep -v '^SET transaction_timeout' \
     | ssh <alias-da-vps> "docker exec -i platform-postgres psql -U <produto> <produto>"
   ```

4. Variáveis que o app exige mesmo sem uso (por exemplo, armazenamento de objetos) podem receber valores **inválidos** de propósito (um endereço que não resolve), para o app subir sem escrever no armazenamento real.
5. Os jobs agendados rodam na cópia. A trava entre instâncias fica no banco, que é outro: ela **não** protege a produção real, por isso o passo 1 importa.
6. Confira: health `UP`, tabelas restauradas, chave com prefixo no Redis (e chave sem prefixo recusada), conexões no vhost do RabbitMQ, evento de relay STOMP disponível, traces na organização do produto.

## 19.5 Esteira (etapas reutilizáveis)

Mesmo desenho da [página 12](12-Deploy-de-um-app-com-CI-CD), com a etapa de qualidade adaptada: testes com banco, Redis e RabbitMQ descartáveis e o plugin STOMP habilitado.

- **Imagem** publicada no GHCR **em minúsculas** (`ghcr.io/<dono>/<imagem>`).
- **`IMAGE_OWNER`** (dono do pacote) fica no `.env` da pasta do app, definido uma vez; o deploy só troca o `IMAGE_TAG`.
- **Gatilho:** a branch de migração roda o pipeline inteiro até o deploy; o smoke público só liga depois da virada do DNS (`<PRODUTO>_SMOKE_ENABLED`).
- **Ambiente do GitHub** próprio da VPS nova, separado do ambiente do servidor antigo.
- **Aviso no Discord** é obrigatório: sem o webhook a etapa falha de propósito.

### Chave SSH: uma por **produto**, não por repositório

Um produto costuma ter vários repositórios (API, web, outros serviços). Todos fazem deploy com **a mesma chave de CI do produto**: o script de deploy já recebe produto e serviço por argumento, e separar por repositório só multiplica credenciais sem reduzir risco real. O que **não** se compartilha: a chave entre produtos diferentes e o secret com o `.env.production` (um por serviço).

| Onde guardar | Observação |
|---|---|
| Secret da **organização**, liberado só aos repositórios do produto | cadastra uma vez. Em organização no plano gratuito, repositório privado pode não ter acesso a secrets de organização: confira antes |
| Secret de **cada repositório** | funciona sempre; é um comando por repositório |

**Guarde a chave privada num arquivo seu**, fora de qualquer repositório (por exemplo `~/.ssh/<produto>_ci`, com cópia no gerenciador de senhas). Um secret do GitHub só aceita gravação: nem o dono consegue ler o valor depois. Sem o arquivo, cada repositório novo do produto obriga a gerar outra chave e regravar a de todos os que já a usam. Com o arquivo, um repositório novo é um comando (`gh secret set <PREFIXO>_SSH_PRIVATE_KEY -R <org>/<repo> < arquivo`) mais os valores de host, usuário e `known_hosts`, que são os mesmos do produto. Compare a chave de host com a que seu computador já confia antes de gravá-la.

Para **trocar** a chave: acrescente a nova ao `authorized_keys` (comentário com mês e ano), teste o login só com ela, regrave o secret em todos os repositórios do produto, rode um deploy de cada um e só então retire a linha antiga (deixando cópia do arquivo). Enquanto as duas valem, nenhum deploy quebra.

Use nomes com prefixo da VPS nova para não sobrescrever os secrets do workflow antigo, que continuam em uso até a virada. Endurecimento recomendado depois do primeiro deploy: limitar a chave de CI, no `authorized_keys`, a um script que só aceite os comandos do deploy.

## 19.6 O que fica para a virada

- Entrar na rede `proxy` (dá saída à internet; só então ligue e-mail, pagamentos e IA com as chaves reais).
- Bloco no proxy e registro DNS; smoke público.
- Restic (backup) e a decisão sobre o front que chama a API.

## 19.7 Verificação

```bash
docker ps --filter name=<produto>-api-production --format '{{.Names}}\t{{.Status}}'
docker exec <produto>-api-production curl -s http://127.0.0.1:<porta>/actuator/health
tail -3 /srv/infra-vps/apps/<produto>/production/api/deploy.log
docker network inspect proxy --format '{{range .Containers}}{{.Name}} {{end}}'
```

Deve mostrar *healthy*, `{"status":"UP"}`, a última linha `ok ... healthy` e a API **fora** da lista da rede `proxy` (antes da virada).

## 19.8 O front (BFF) do mesmo produto

O web (interface mais camada que chama a API) segue a mesma esteira, com estas diferenças:

| Ponto | Como é |
|---|---|
| **Chamada à API** | `API_INTERNAL_URL` aponta para o contêiner da API pela rede `data` (`http://<produto>-api-production:<porta>/api/v1`), sem passar pela internet nem pelo proxy |
| **Variáveis públicas do bundle** (`NEXT_PUBLIC_*`) | são **embutidas na imagem no build**. Ficam numa **variável do repositório** (valores públicos, uma por linha) lida pelo pipeline; mudou o domínio, mude a variável e rode o pipeline de novo |
| **Segredos de runtime** | um secret por serviço (`<PRODUTO>_WEB_ENV_PRODUCTION`) vira o `.env.production` |
| **Redes** | `proxy` e `data` (precisa de saída para serviços externos de monitoramento); sem rota no proxy até a virada |
| **Chave SSH do CI** | **a mesma** do produto, cadastrada em cada repositório. Se a chave privada original se perder (secrets não podem ser lidos de volta), gere uma nova, troque a linha no `authorized_keys` (identificada pelo comentário) e regrave o secret em **todos** os repositórios do produto |

### Telemetria pronta, ligada depois

A imagem já carrega um *preload* (`node --import ./otel.mjs`) que **não faz nada** sem `OTEL_EXPORTER_OTLP_ENDPOINT` e, com ele, envia traces por OTLP/HTTP (HTTP e `fetch`). Qualquer falha é registrada e ignorada. Para ligar ao OpenObserve sem refazer a imagem:

```bash
install -m 600 /srv/secrets/<produto>-observability.env /srv/secrets/<produto>-web-observability.env
# refaça o deploy do web (o compose lê o arquivo se existir)
```

O nome do serviço (`OTEL_SERVICE_NAME`) já vem do `compose.yaml`, então os traces do front e da API chegam separados na mesma organização.

## 19.9 Painel ou front sem dados próprios

Nem todo serviço do produto precisa de Postgres, Redis ou RabbitMQ. Um painel interno que só entrega a interface e repassa as chamadas à API (um servidor Node pequeno na frente de arquivos estáticos) **não recebe nada disso**: quem acessa os dados é a API. Antes de provisionar, procure no código por clientes de banco, de cache, de fila e de WebSocket direto (`grep -rniE "redis|rabbit|amqp|stomp|postgres|jdbc"`). Sem ocorrências, os recursos da seção 19.2 não se aplicam.

| Ponto | Como é |
|---|---|
| **Compose** | `apps/<produto>/production/<serviço>/compose.yaml`, com porta interna da faixa do produto, redes `proxy` e `data` e limites de memória e CPU menores (o servidor só repassa) |
| **Variáveis de runtime** | só a origem pública e o nome do cookie, no secret do serviço (`<PRODUTO>_<SERVIÇO>_ENV_PRODUCTION`). A porta e `API_INTERNAL_URL` ficam no compose, que prevalece sobre o `.env.production` |
| **Sem segredo no bundle** | a interface é estática; o token da API vive só no cookie de sessão do navegador |
| **Esteira** | a mesma da seção 19.5: qualidade, imagem, varredura, deploy com rollback, smoke (só depois do DNS) e aviso |
| **Aceite de origem** | a API precisa listar a origem pública do painel nas origens permitidas (CORS e WebSocket); confira antes da virada, não depois |
| **Telemetria** | mesma estratégia da seção 19.8. Se o servidor não carrega o `node_modules` do app inteiro, as dependências do OpenTelemetry vão num `package.json` e lockfile próprios, instalados num estágio à parte da imagem; assim ela não carrega o front |

Regra para o `pnpm`/`npm` do estágio de telemetria: use `--frozen-lockfile --prod --ignore-scripts` e, se o repositório for um *workspace* do pnpm, `--ignore-workspace`.

## 19.10 Site estático (nginx) e etapas extras na esteira

Um site de arquivos estáticos (por exemplo documentação de componentes) é o caso mais simples: **só nginx**, sem variáveis de runtime e sem dados.

| Ponto | Como é |
|---|---|
| **Porta** | o nginx escuta na porta da faixa do produto (altere `listen` no `nginx.conf` da imagem, `EXPOSE` e o `HEALTHCHECK`), sem mapear porta no host |
| **Compose** | só a rede `proxy`; sistema de arquivos somente leitura (`read_only: true` com `tmpfs` em `/tmp`), usuário sem privilégios, `cap_drop: [ALL]`, memória e CPU mínimas |
| **Runtime env** | o deploy exige que o `.env.production` exista. Sem variáveis, passe um comentário no secret do workflow (`RUNTIME_ENV: "# sem variáveis de runtime"`) em vez de criar um secret vazio |
| **Telemetria** | não há aplicação para instrumentar. O acesso fica nos logs do contêiner até existir coletor de logs; não crie alerta de "sem dados" para ele |
| **Health do smoke** | `health_path` do `smoke-test.yml` aponta para o endpoint do nginx (por exemplo `/healthz`) |

**Etapas extras** (comparação visual, auditoria de acessibilidade, publicação de pacote): entram como etapa reutilizável própria, em paralelo ao build e **fora** das dependências do deploy. Assim um resultado a revisar não impede a entrega, mas aparece no aviso final, porque o `notify` recebe todas as etapas. Mantenha a publicação de pacote (npm, por exemplo) num workflow separado, para não depender do deploy da VPS.

## 19.11 Next.js (modo standalone)

O Next em modo `standalone` copia só as dependências que ele rastreia, então o pacote de telemetria **não** vai junto. Use o mesmo desenho da seção 19.9: `package.json` e lockfile próprios para o OpenTelemetry, um estágio de imagem que os instala e `CMD ["node", "--import", "./otel/otel.mjs", "server.js"]`. Dois cuidados:

- As variáveis `NEXT_PUBLIC_*` são **embutidas no build**. Use uma variável do repositório (`KVM4_<APP>_PUBLIC_ENV`, uma linha por variável) repassada como `build_args`, com valor padrão público na própria expressão do workflow (`vars.X || 'NEXT_PUBLIC_...=...'`) para o build não sair sem destino.
- Se o app só repassa chamadas à API, o compose define `PORT` e `API_INTERNAL_URL` e o secret do serviço traz só a origem pública e o nome do cookie; nenhum segredo de API entra na imagem.


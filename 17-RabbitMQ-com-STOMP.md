# 17. RabbitMQ com STOMP (relay de mensagens)

Um único RabbitMQ para vários produtos, **sem que um enxergue as filas do outro**, com o plugin **STOMP** ligado para quem usa um *relay* de mensagens (por exemplo, o `StompBrokerRelay` do Spring). O isolamento é por **vhost**: cada produto tem um vhost e um usuário que só existe nele.

> **Estado na referência: no ar.** A linha `platform/rabbitmq` do `services.list` já vem ativa (nada a descomentar). Em uma VPS nova, siga a seção 17.2 e passe sempre a pasta ao `up.sh`.

```
app A ──(usuário a, vhost "a")──┐
app B ──(usuário b, vhost "b")──┼──► platform-rabbitmq (rede interna `data`)
                                │       AMQP 4132 · STOMP 4133 · gestão 4134 (nenhuma publicada no host)
administrador (docker exec / túnel SSH) ─┘
```

## 17.1 Como o isolamento funciona

| Mecanismo | O que garante |
|---|---|
| **Um vhost por produto** | filas, exchanges e bindings de um produto não existem no vhost do outro |
| **Usuário do produto com permissão só no próprio vhost** | tentar conectar em outro vhost (por AMQP ou STOMP) é recusado |
| **Sem etiqueta de gestão** | o produto não entra na API nem no painel; só o administrador |
| **Sem `guest`** | o administrador é criado na primeira subida com o nome e a senha do `.env` |

Dentro do próprio vhost o produto tem `configure`, `write` e `read` totais: ele cria e apaga suas filas e exchanges à vontade, sem afetar ninguém.

## 17.2 Ligar o serviço

```bash
cd /srv/infra-vps
git pull
cp platform/rabbitmq/.env.example platform/rabbitmq/.env
sed -i "s/^RABBITMQ_DEFAULT_PASS=.*/RABBITMQ_DEFAULT_PASS=$(openssl rand -hex 24)/" platform/rabbitmq/.env
chmod 600 platform/rabbitmq/.env
scripts/up.sh platform/rabbitmq
scripts/rabbitmq-selftest.sh
```

A senha é gerada na VPS e nunca impressa; use só letras e números. Ela só vale na **primeira** subida (o administrador `platform_admin` nasce com ela); depois, troque por `rabbitmqctl change_password`, pois mudar o `.env` não basta. O autoteste deve terminar com `TUDO ISOLADO`. Depois de ligar, **atualize o diagrama** ([página 15](15-Diagrama-da-plataforma)): confirme que ele indica "no ar".

## 17.3 Criar o vhost e o usuário de um produto

```bash
scripts/rabbitmq-create-vhost.sh <produto> /srv/secrets/<produto>-rabbitmq.env
```

O arquivo (modo 600) contém:

```
RABBITMQ_HOST=platform-rabbitmq
RABBITMQ_AMQP_PORT=4132
RABBITMQ_STOMP_PORT=4133
RABBITMQ_VHOST=<produto>
RABBITMQ_USER=<produto>
RABBITMQ_PASSWORD=<senha>
RABBITMQ_AMQP_URL=amqp://<produto>:<senha>@platform-rabbitmq:4132/<produto>
```

Entregue o arquivo ao app pelo `env_file` do `compose.yaml` (não anexe ao `.env.production`: o deploy do CI reescreve esse arquivo a cada entrega) e coloque o app na rede `data`:

```yaml
    env_file:
      - .env.production
      - /srv/secrets/<produto>-rabbitmq.env
    networks: [data, proxy]
```

## 17.4 Configurar o relay STOMP (exemplo Spring)

O navegador **não** fala com o RabbitMQ: ele conecta por WebSocket ao seu app, e o app repassa as mensagens ao RabbitMQ por STOMP/TCP (o plugin *Web STOMP*, que exporia WebSocket direto, fica desligado).

```java
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {

  @Value("${RABBITMQ_HOST}")        String host;
  @Value("${RABBITMQ_STOMP_PORT}")  int port;
  @Value("${RABBITMQ_VHOST}")       String vhost;
  @Value("${RABBITMQ_USER}")        String user;
  @Value("${RABBITMQ_PASSWORD}")    String pass;

  @Override
  public void configureMessageBroker(MessageBrokerRegistry registry) {
    registry.setApplicationDestinationPrefixes("/app");
    registry.enableStompBrokerRelay("/topic", "/queue")
        .setRelayHost(host).setRelayPort(port)
        .setVirtualHost(vhost)                       // cabeçalho "host" do CONNECT = vhost do produto
        .setClientLogin(user).setClientPasscode(pass)
        .setSystemLogin(user).setSystemPasscode(pass);
  }
}
```

Pontos de atenção:

- **`setVirtualHost` é obrigatório.** Sem ele o relay tenta o vhost `/`, ao qual o usuário do produto **não** tem acesso, e a conexão é recusada.
- Destinos `/topic/...` usam a exchange `amq.topic` **do vhost do produto**; `/queue/...` criam filas nesse vhost. Dois produtos podem usar o mesmo nome de destino sem colidir.
- Fora do Spring, qualquer cliente STOMP serve: envie `login`, `passcode` e `host:<vhost>` no `CONNECT`.

## 17.5 Painel de gestão

A porta 4134 **não** é publicada. Para abrir o painel, use um túnel SSH até o contêiner (mesmo método da [página 13](13-Acessar-o-banco-pelo-DBeaver)):

```bash
docker inspect -f '{{(index .NetworkSettings.Networks "data").IPAddress}}' platform-rabbitmq
```

No seu computador, abra o túnel (deixe a janela aberta) e acesse `http://localhost:15672`:

```bash
ssh -N -L 15672:<IP-DO-CONTEINER>:4134 <alias-ssh-da-vps>
```

Entre com o administrador (`platform_admin`). A senha dele está em `platform/rabbitmq/.env` (`RABBITMQ_DEFAULT_PASS`), enquanto não for trocada por `rabbitmqctl`; leia-a no terminal, nunca no chat. Se um produto precisar ver **as próprias** filas, dê a ele a etiqueta `management` (`rabbitmqctl set_user_tags <produto> management`): ele continua enxergando só o seu vhost.

## 17.6 Provar que está isolado

```bash
scripts/rabbitmq-selftest.sh
```

Cria dois produtos temporários e confirma: cada um conecta (STOMP) só no próprio vhost; conexão em outro vhost, no `/`, com senha errada ou como `guest` é recusada; sem etiqueta não há acesso à API de gestão; com `management` o produto lê só as próprias filas e não lista usuários nem vhosts alheios. Apaga tudo no fim. Rode depois de qualquer mudança em `rabbitmq.conf`, `enabled_plugins` ou nos scripts.

## 17.7 Limites e cuidados

| Assunto | Situação |
|---|---|
| Memória | alarme a 384 MB (`vm_memory_high_watermark`); acima disso o broker **freia os produtores** de todos os produtos |
| Disco | alarme com menos de 1 GB livre |
| Vizinho barulhento | uma fila que cresce sem consumidor enche a memória de todos: defina `x-message-ttl`/`max-length` nas filas |
| Persistência | filas e mensagens *duráveis* ficam no volume `platform-rabbitmq-data` |
| Backup | **não** coberto pelo Restic desta receita. Mensagens são trânsito; o dado durável fica no PostgreSQL |
| Troca de senha | `rabbitmqctl change_password <produto> <nova>` e atualize o arquivo do produto |
| Remover um produto | `rabbitmqctl delete_user <produto>` e `rabbitmqctl delete_vhost <produto>` |
| Cluster / alta disponibilidade | fora do escopo: é um nó único |

## 17.8 Verificação

```bash
docker ps --filter name=platform-rabbitmq --format '{{.Names}}\t{{.Status}}'
docker exec platform-rabbitmq rabbitmq-diagnostics -q listeners
docker exec platform-rabbitmq rabbitmqctl --quiet list_vhosts
```

Deve mostrar `healthy`, os listeners 4132 (amqp), 4133 (stomp) e 4134 (http), e um vhost por produto.

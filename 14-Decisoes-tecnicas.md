# 14. Decisões técnicas e lições aprendidas

O que foi decidido, o que foi descartado e por quê. Serve para quem for mexer depois entender **o motivo**, não só o comando.

## 14.1 Decisões

| Tema | Decisão | Alternativa descartada | Motivo |
|---|---|---|---|
| Acesso | SSH só por chave, usuário sem root, senha desligada | senha, root | reduz a superfície de ataque; ver [SSH](2-Acesso-seguro-por-SSH) |
| Execução | tudo em Docker, um `compose.yaml` por serviço | instalar na máquina | reprodutível, isolado, fácil de recriar |
| Receita | repositório Git clonado na VPS; `scripts/up.sh` sobe tudo | comandos soltos, painel do provedor | a VPS se reconstrói com um comando; histórico no Git |
| Redes | `data` (interna, sem internet) e `proxy` (entrada e saída) | rede única | o banco nunca alcança a internet nem é alcançado de fora |
| Portas | só o proxy publica porta (80/443); apps usam `expose` em faixa observável (4100–4129 apps, 4130–4139 dados) | portas padrão (3000, 5432) | menos exposição e menos colisão; fácil de ver no que está ocupado |
| Banco | um PostgreSQL da plataforma, **um banco e um usuário por produto** | um banco por app em contêiner próprio | menos peças; isolamento por usuário e `REVOKE` de `PUBLIC` |
| Redis | **uma instância compartilhada, um usuário ACL por produto restrito ao prefixo `<produto>:`** | bancos numerados (não isolam); uma instância por produto | isola sem multiplicar contêineres; ver [página 16](16-Redis-compartilhado) |
| Mensageria | **um RabbitMQ compartilhado, um vhost e um usuário por produto, STOMP por TCP (relay), sem Web STOMP** | uma instância por produto; Web STOMP exposto ao navegador | isola filas sem multiplicar contêineres; o navegador fala só com o app; ver [página 17](17-RabbitMQ-com-STOMP) |
| Observabilidade | **um OpenObserve compartilhado, uma organização e um usuário por produto, entrada por OTLP** | SigNoz (ClickHouse pesado); Prometheus + Loki + Grafana (mais peças) | cobre logs, métricas e traces com um contêiner de poucas centenas de MB; ver [página 18](18-Observabilidade-com-OpenObserve) |
| Credenciais de app migrado | **infraestrutura gerada na VPS (`<produto>-api-infra.env`), só segredos do produto no GitHub; uma chave de CI por produto** | tudo em um secret do repositório; uma chave por repositório | senhas de banco/Redis/RabbitMQ nunca passam pelo GitHub e rotacionam sem mexer no CI; ver [página 19](19-Migrar-uma-API-Spring-para-a-plataforma) |
| Senhas | geradas na VPS, em arquivos de modo 600 | variáveis no compose, no Git ou em chat | nada de segredo fora da VPS |
| Backup | `pg_dump` + Restic para armazenamento de objetos, retenção por política, *heartbeat* obrigatório, timer systemd por banco | cópia manual, só do disco | mesmo modelo já validado em produção; ver [Backup](8-Backup-e-restauracao) |
| Imagens | o CI constrói e publica no registro, **tag imutável (sha do commit)**; a VPS só baixa | construir na VPS, `:latest` | VPS pequena não compila; rollback = tag anterior |
| Pipeline | etapas separadas e em ramos paralelos, aviso obrigatório | um job linear | mais rápido, mais legível, falha localizada |
| Workflows | ficam no repositório do **app** | centralizar no `infra-vps` | o app evolui o pipeline junto com o código; `infra-vps` é só a receita da VPS |
| Deploy | script na VPS com espera de *healthy* e **rollback automático** | `docker compose up` cego | falha não derruba o que estava no ar |
| Proxy | **Caddy** | Nginx | HTTPS automático e config curta; ver [página 10](10-Proxy-e-HTTPS) |
| Cloudflare | proxy ligado, SSL/TLS em **Full (strict)** | *Flexible* | os dois trechos com HTTPS válido; sem laço de redirecionamento |
| Imagens enviadas | convertidas para WebP antes de gravar | gravar o original | arquivos menores, padrão único |
| Dependência de build | pacotes só de build ficam em `devDependencies` | tudo em `dependencies` | a auditoria de produção não acusa o que não vai para produção |
| Actions de terceiros | fixadas por commit completo quando tocam imagens ou segredos | tag móvel | uma tag pode ser reapontada |
| QA | script local + hook no `git push` | só o CI | o erro aparece antes de subir, não depois |
| Acesso ao banco | túnel SSH e usuário só de leitura | abrir a porta do banco | [página 13](13-Acessar-o-banco-pelo-DBeaver) |

## 14.2 Lições aprendidas

| O que aconteceu | Causa | Como evitar |
|---|---|---|
| Deploy falhou na etapa que grava o `.env.production` | o secret estava só no *Environment*; o job que o repassa não declara ambiente | criar como *Repository secret* |
| Workflow antigo passou a apontar para o servidor novo | os dois usavam o mesmo nome de secret (`SSH_*`) | nomes por produto, ou pausar o workflow antigo antes |
| Scan quebrou em 2 s, antes de qualquer passo | a versão da action (`0.28.0`) não existe; a tag real começa com `v` | o script de QA confere se cada `uses:` resolve |
| Auditoria acusou vulnerabilidade HIGH | pacote só de build estava em `dependencies` | mover para `devDependencies` |
| Nomes de jobs repetidos na tela (`build / build`) | job chamador e chamado com o mesmo nome | nome descritivo no job da etapa reutilizável |
| A palavra do nome de usuário aparece como `***` nos logs | o GitHub mascara valores de secrets | cosmético; ignorar |
| Certificado falhou nas primeiras tentativas | o DNS ainda apontava para o servidor antigo | virar o DNS e `docker restart platform-proxy` |
| Segredos apareceram em capturas de tela | foram fotografados campos com valores | conferir o campo sem expor as linhas; **rotacionar** o que vazou |
| Comando rodou no servidor errado | alias SSH existe só no computador local | olhar o prompt (`usuario@host`) antes de colar |
| `clip` não existe na VPS | é um comando do Windows | usar `clip` só no Git Bash local |

## 14.3 Melhorias recomendadas

Passos que a receita deixa para quem precisar:

- Registrar o **IP real do visitante** quando há CDN ou proxy de DNS na frente (`trusted_proxies` no proxy e o cabeçalho de IP do provedor).
- Restringir as portas 80/443 aos intervalos de IP do CDN no firewall.
- Configurar backup (Restic) para todo banco que não seja descartável, e **testar uma restauração**.
- Monitoramento (métricas e painéis), em uma segunda fase.
- Ao migrar de outro servidor: revogar as credenciais antigas, fechar a porta do banco antigo e só desligar o servidor antigo depois de alguns dias estável.

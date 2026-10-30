# 15. Diagrama da plataforma

Mapa de tudo que roda e de como as peças se falam. Os diagramas abaixo são texto (Mermaid) e o GitHub os desenha.

> **Regra: todo escopo novo atualiza este diagrama no mesmo trabalho.** Serviço de plataforma novo (`platform/`), tipo novo de app, banco, domínio, integração externa, rotina de backup ou etapa de pipeline entram aqui **antes** de o trabalho ser dado como concluído. O `scripts/validate.sh` falha se um serviço de `platform/` não aparecer em `docs/diagrama.md`. A fonte versionada é `docs/diagrama.md` no repositório; esta página é a mesma cópia, para leitura na Wiki.

## 15.1 Arquitetura (o que roda e em quais redes)

```mermaid
flowchart LR
  visitante([Visitante]) -->|HTTPS| cf["Cloudflare<br/>DNS e proxy · SSL Full strict"]
  admin([Administrador]) -->|"painel de observabilidade"| zt["Cloudflare Zero Trust (Access)<br/>só o administrador passa"]
  zt --> cf
  cf -->|80, 443| proxy

  subgraph vps["VPS (Docker)"]
    subgraph rproxy["rede proxy (entrada e saída)"]
      proxy["platform-proxy<br/>Caddy · 80/443 · HTTPS automático"]
      app["[produto]-[serviço]-production<br/>porta interna 41xx"]
    end
    subgraph rdata["rede data (interna, sem internet)"]
      postgres[("platform-postgres<br/>:4130")]
      redis[("platform-redis<br/>:4131 · 1 usuário ACL por produto")]
      rabbit[("platform-rabbitmq (no ar)<br/>AMQP 4132 · STOMP 4133 · 1 vhost por produto")]
      obs[("platform-openobserve (no ar)<br/>:4140 · 1 organização por produto")]
    end
    proxy -->|reverse_proxy| app
    app -->|"DATABASE_URL (rede data)"| postgres
    app -->|"REDIS_URL (só o prefixo do produto)"| redis
    app -.->|"AMQP ou STOMP relay (só o vhost do produto)"| rabbit
    app -.->|"OTLP: logs, métricas e traces (só a organização do produto)"| obs
    proxy -->|"painel (já autenticado pelo Zero Trust, mais o login do OpenObserve)"| obs
  end

  app -->|"arquivos enviados (credencial própria)"| r2[("Cloudflare R2<br/>uploads dos apps · opcional")]
  proxy -.->|"emite e renova certificado"| le["Autoridade de certificados"]
```

| Serviço | Pasta | Redes | Porta interna | Publicada no host |
|---|---|---|---|---|
| proxy | `platform/proxy` | proxy | — | 80, 443, 443/udp |
| postgres | `platform/postgres` | data | 4130 | não |
| redis | `platform/redis` | data | 4131 | não |
| rabbitmq | `platform/rabbitmq` | data | 4132, 4133, 4134 | não |
| observability / openobserve | `platform/observability` | data, proxy | 4140, 4141 | não |
| app (um por produto e serviço) | `apps/<produto>/production/<serviço>` | proxy, data | 4100–4129 | não |

## 15.2 CI/CD (do push ao ar)

```mermaid
flowchart LR
  dev([git push na main]) --> quality["quality<br/>lint, tipos, testes"]
  quality --> build["build<br/>imagem, tag = sha"]
  quality --> audit["audit<br/>dependências"]
  build --> ghcr[("GHCR")]
  build --> scan["scan<br/>Trivy"]
  build --> deploy["deploy<br/>SSH + deploy-service.sh"]
  deploy -->|"pull da tag"| ghcr
  deploy --> vps["VPS: app<br/>healthy ou rollback"]
  deploy --> smoke["smoke<br/>URL pública"]
  quality & audit & build & scan & deploy & smoke --> notify["notify<br/>Discord, sempre"]
```

## 15.3 Dados e backup

```mermaid
flowchart LR
  timer["timer systemd<br/>1 por banco"] --> run["backup-run.sh"]
  run -->|"pg_dump -Fc"| postgres[("platform-postgres")]
  run -->|"pg_restore --list<br/>(valida o dump)"| run
  run -->|"restic backup + forget"| repo[("Cloudflare R2<br/>repositório Restic, criptografado")]
  run -->|"heartbeat"| hb["serviço de heartbeat"]
  restore["backup-restore.sh"] -->|"restic restore"| repo
  restore --> postgres
```

## 15.4 Acesso administrativo

```mermaid
flowchart LR
  eu([Administrador]) -->|"SSH com chave"| vps["VPS (usuário sem root)"]
  eu -->|"DBeaver: túnel SSH"| vps
  vps -->|"docker exec / psql"| postgres[("platform-postgres")]
  vps -->|"git pull"| repo["infra-vps (GitHub)"]
  ci(["GitHub Actions"]) -->|"SSH com chave do CI"| vps
  eu -->|"painel: Zero Trust (Access) + login do OpenObserve"| cdn["Cloudflare Zero Trust (Access)"]
  cdn --> vps
```

Notas de segurança:

- **Zero Trust:** o painel de observabilidade só é alcançado depois de uma política do Cloudflare Zero Trust (Access) que libera o administrador; o login do OpenObserve é a segunda camada. Nenhuma porta de administração fica aberta na VPS: o acesso é por SSH com chave ou por túnel SSH.
- **R2:** é o único armazenamento de objetos da plataforma. Os **uploads** dos apps e os **backups** (repositório Restic, criptografado) usam credenciais separadas (as dos apps ficam no secret de cada aplicação; as do backup, em `platform/backup`).

## 15.5 Onde cada escopo está documentado

| Escopo | Páginas |
|---|---|
| VPS, SSH, firewall, Docker | [1](1-Preparar-a-VPS), [2](2-Acesso-seguro-por-SSH), [3](3-Firewall-e-protecao), [4](4-Docker) |
| Receita e PostgreSQL | [5](5-Clonar-a-receita), [6](6-Subir-o-PostgreSQL), [7](7-Criar-o-banco-de-um-produto) |
| Backup | [8](8-Backup-e-restauracao), [produção](Backup-processo-em-producao), [migrar](Migrar-um-backup-existente) |
| Padrões | [9](9-Padroes-da-plataforma) |
| Proxy e DNS | [10](10-Proxy-e-HTTPS), [11](11-Publicar-um-app-e-virar-o-DNS) |
| CI/CD | [12](12-Deploy-de-um-app-com-CI-CD) |
| Banco por interface gráfica | [13](13-Acessar-o-banco-pelo-DBeaver) |
| Redis compartilhado | [16](16-Redis-compartilhado) |
| RabbitMQ com STOMP | [17](17-RabbitMQ-com-STOMP) |
| Observabilidade com OpenObserve | [18](18-Observabilidade-com-OpenObserve) |
| Decisões e lições | [14](14-Decisoes-tecnicas) |

## 15.6 Como atualizar

1. Edite `docs/diagrama.md` no repositório: acrescente o serviço ao diagrama 15.1 e à tabela, e as etapas ou ligações novas aos outros.
2. Rode `scripts/validate.sh`: ele acusa serviço que ainda não está no diagrama.
3. Copie o conteúdo para esta página (mantenha a regra do topo e a seção 15.5).
4. Registre a mudança no histórico abaixo.

## 15.7 Histórico

| Data | Mudança |
|---|---|
| 2026-10-29 | Versão inicial: proxy, postgres, app, CI/CD, backup e acesso administrativo. |
| 2026-10-29 | Redis compartilhado com isolamento por usuário ACL e prefixo de chave. |
| 2026-10-29 | RabbitMQ com STOMP preparado (desligado): um vhost e um usuário por produto. |
| 2026-10-29 | OpenObserve preparado (desligado): logs, métricas e traces por OTLP, uma organização e um usuário por produto. |
| 2026-10-29 | OpenObserve no ar: o painel sai pelo proxy atrás de uma camada de acesso (controle de acesso do DNS/CDN, só o administrador); os apps enviam traces pela rede `data`; alertas por organização com destino de chat. |
| 2026-10-29 | RabbitMQ no ar. API Spring em validação na plataforma (só rede `data`, sem DNS), com receita própria, credenciais de infraestrutura só na VPS e deploy pelas etapas reutilizáveis ([página 19](19-Migrar-uma-API-Spring-para-a-plataforma)). |
| 2026-10-30 | Diagramas passam a nomear o Cloudflare R2 (uploads e backups) e o Cloudflare Zero Trust (Access) na frente do painel de observabilidade. |

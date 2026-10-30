# 12. Deploy de um app com CI/CD

Como um app (Next.js, API, etc.) vai do `git push` ao ar na VPS, com testes, varredura, rollback automático e aviso obrigatório. A VPS **nunca recebe código-fonte nem compila nada**: ela só baixa uma imagem pronta.

## 12.1 O fluxo

```
push na main
   │
   quality (lint, tipos, testes) ──┬── build (imagem → GHCR, tag = sha do commit) ──┬── deploy (VPS) ── smoke ──┐
                                   │                                                └── scan (Trivy) ───────────┤
                                   └── audit (dependências) ─────────────────────────────────────────────────────┴── notify (sempre)
```

| Etapa | O que faz | Bloqueia o deploy? |
|---|---|---|
| quality | lint, tipos e testes (`pnpm qa`) | sim |
| audit | `pnpm audit --prod` (vulnerabilidade HIGH ou pior) | não (informativo) |
| build | gera a imagem e publica no GHCR com a tag do commit | sim |
| scan | Trivy procura vulnerabilidades HIGH/CRITICAL na imagem | não (relatório no resumo) |
| deploy | grava o `.env.production`, troca a tag, espera *healthy*, **volta sozinho se falhar** | sim |
| smoke | testa a URL pública depois do deploy | só liga depois da virada do DNS |
| notify | mensagem no Discord com o resultado de cada etapa; **roda sempre** | n/a |

Os ramos paralelos (build e audit juntos, deploy e scan juntos) deixam o pipeline mais rápido e fácil de ler que uma fila única.

## Ramos: `sandbox` → `preview` → `main`

Os apps seguem três ramos que sobem em ordem. A mudança nasce no `sandbox`, é promovida ao `preview` e só chega à `main` depois de conferida.

| Ramo | Papel | O que dispara |
|---|---|---|
| `sandbox` | trabalho do dia a dia | *Quality Check* (lint, tipos e testes), em push e em pull request |
| `preview` | conferência antes de ir ao ar | o mesmo *Quality Check* |
| `main` | produção | o pipeline completo e o deploy na VPS |

Nunca use `git push --force` nesses ramos. O pipeline de produção também aceita rodar à mão (`workflow_dispatch`) com `image_tag`, que é o rollback manual, e usa `concurrency` sem cancelar o deploy em andamento. Esta receita cobre só a produção na VPS; um ambiente de preview, se existir, fica fora dela.

## 12.2 Onde fica cada coisa

- **Workflows reutilizáveis**: ficam no **repositório do app** (`.github/workflows`), uma etapa por arquivo (`quality`, `build-image`, `image-scan`, `deploy-service`, `smoke-test`, `notify`) e um orquestrador (`production-vps.yml`). Este repositório (`infra-vps`) não guarda workflows; ele só guarda a **receita da VPS**.
- **Receita do serviço**: `apps/<produto>/production/web/compose.yaml` neste repositório.
- **Nomes dos jobs** distintos entre quem chama e quem é chamado (evita "build / build" na tela).

## 12.3 Secrets e variáveis no GitHub

Em *Settings → Secrets and variables → Actions*.

| Nome | Tipo | Conteúdo |
|---|---|---|
| `SSH_HOST` | secret | IP da VPS |
| `SSH_USERNAME` | secret | usuário de deploy (sem root) |
| `SSH_PRIVATE_KEY` | secret | chave **só do CI** (veja 12.4) |
| `SSH_KNOWN_HOSTS` | secret | linha com a chave pública do servidor |
| `<PRODUTO>_ENV_PRODUCTION` | secret | conteúdo completo do `.env.production` do app |
| `DISCORD_WEBHOOK_PRODUCTION` | secret | URL do webhook do canal de avisos |
| `<PRODUTO>_PUBLIC_URL` | variável | URL pública, **sem barra no final** |
| `<PRODUTO>_SMOKE_ENABLED` | variável | `true` só depois que o DNS apontar para a VPS |

Pontos que já deram problema:

- **`<PRODUTO>_ENV_PRODUCTION` precisa ser *Repository secret*.** Como *Environment secret* ele chega **vazio** ao job que o repassa, e o deploy gravaria um `.env.production` vazio.
- **Não reaproveite nomes de secrets de outro workflow.** Salvar `SSH_HOST` novo sobrescreveu o valor que o workflow antigo (outro servidor) usava. Se os dois precisarem coexistir, use nomes por produto.
- A barra final em `<PRODUTO>_PUBLIC_URL` vira parte da URL do build e do teste de saúde.

## 12.4 Chave SSH exclusiva do CI

Gere na sua máquina, uma chave por produto, sem senha, usada só pelo GitHub:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/<produto>_ci_deploy -C <produto>-ci -N ""
ssh <alias-da-vps> 'cat >> ~/.ssh/authorized_keys' < ~/.ssh/<produto>_ci_deploy.pub
ssh -i ~/.ssh/<produto>_ci_deploy -o IdentitiesOnly=yes <usuario>@<IP-DA-VPS> echo ok
```

Cole a **privada** em `SSH_PRIVATE_KEY` (`clip < ~/.ssh/<produto>_ci_deploy`) e depois apague o arquivo local. Se a chave vazar, remova só a linha dela do `authorized_keys`; a sua chave pessoal continua intacta.

`SSH_KNOWN_HOSTS` impede que o CI aceite um servidor falso. Monte a linha a partir do próprio servidor:

```bash
echo "<IP-DA-VPS> $(ssh <alias-da-vps> 'cut -d" " -f1,2 /etc/ssh/ssh_host_ed25519_key.pub')"
```

## 12.5 O que o `deploy-service.sh` faz

`scripts/deploy-service.sh <produto> <serviço> <tag>` roda **na VPS**, chamado pelo workflow:

1. lê a tag atual do `.env` (a "anterior");
2. grava `IMAGE_TAG=<tag nova>` no `.env`, preservando as outras linhas;
3. `docker compose pull` e `up -d --wait` (espera o healthcheck);
4. se ficar *healthy*, registra em `deploy.log` e termina;
5. se falhar, **volta à tag anterior** e sobe de novo.

**Rollback manual:** rode o workflow na aba Actions informando `image_tag` com a tag que quer restaurar. O build é pulado e só o deploy roda.

## 12.6 Primeira vez de um app novo

1. Copie o modelo: `apps/<produto>/production/web/` já traz `compose.yaml`, `.env.example` e `.env.production.example` (só os **nomes** das variáveis).
2. Crie o banco do produto ([página 7](7-Criar-o-banco-de-um-produto)); a `DATABASE_URL` sai do arquivo gerado, que o `compose.yaml` carrega por `env_file` (não vai no secret do CI).
   Na pasta do serviço, crie o `.env` a partir do `.env.example` e defina, **uma vez e à mão**, `IMAGE_OWNER` (usuário ou organização dona do pacote no GHCR) e `IMAGE_NAME` (o nome da imagem, igual ao do workflow). O `compose.yaml` recusa subir sem `IMAGE_OWNER` (`IMAGE_OWNER obrigatoria`), e o `IMAGE_NAME` padrão do modelo pertence a outro app.
3. Crie os secrets e variáveis da tabela 12.3.
4. Faça o primeiro push na `main`. O deploy grava o `.env.production` e sobe a tag.
5. Habilite o serviço em `services.list` para que `scripts/up.sh` o recrie em uma reconstrução da VPS.
6. Publique o domínio ([página 10](10-Proxy-e-HTTPS)) e vire o DNS ([página 11](11-Publicar-um-app-e-virar-o-DNS)).

## 12.7 QA antes do push

Cada app tem um script que roda **na sua máquina** o mesmo que o CI cobra, e um hook que o executa no `git push`:

1. lint, tipos e testes;
2. auditoria de dependências de produção;
3. confere que cada `uses:` dos workflows aponta para uma versão que **existe** (pega tags erradas antes do CI).

Ative o hook uma vez por clone: `git config core.hooksPath .githooks`. Em emergência, `git push --no-verify` pula, mas o CI cobra do mesmo jeito.

Actions de terceiros que tocam em imagens ou segredos (como o scanner) são fixadas por **commit completo**, com a versão em comentário, em vez de uma tag que pode ser movida.

## 12.8 Verificação

```bash
docker ps --filter name=<produto>-web-production --format '{{.Names}}\t{{.Status}}'
tail -5 /srv/infra-vps/apps/<produto>/production/web/deploy.log
```

Deve mostrar *healthy* e a última linha `ok ... healthy`. Confira também a mensagem no canal do Discord.

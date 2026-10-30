# 9. Padrões da plataforma

Resumo. A versão completa e versionada está em [`docs/padroes.md`](https://github.com/Trinket-OS-BR/infra-vps/blob/main/docs/padroes.md).

| Item | Padrão |
|---|---|
| Contêiner de plataforma | `platform-<serviço>` |
| Contêiner de app | `<produto>-<serviço>-production` |
| Volume | `platform-<serviço>-data`, com `name:` explícito |
| Redes | `data` (interna, bancos) e `proxy` (HTTP, quando o proxy entrar) |
| Portas publicadas no host | só o proxy (80 e 443) |
| Portas internas | faixa observável fora do padrão: apps 4100–4129, dados 4130–4139 |
| Limites | `mem_limit`, `cpus` e `pids_limit` em todo serviço |
| Todo serviço | `restart: unless-stopped`, `init: true`, `healthcheck`, `no-new-privileges`, logs com rotação (`max-size`/`max-file`), rótulos `app.product`, `app.service` e `app.environment` |
| Imagens | sempre versionadas (nunca `:latest`); apps com tag imutável (sha do commit) e `cap_drop: [ALL]` |
| Recursos | limite = pico medido x 3 a 4; soma dos limites <= 75% da RAM; revisar após uma semana com `docker stats` |
| Segredos | `.env` na VPS (600), gerados lá (`openssl rand`), fora do Git; sem senha padrão no compose, obrigatória com `${VAR:?mensagem}` |
| Dados | um banco e um usuário por produto; todo banco em `backups.list`; acesso por `docker exec` ou túnel SSH, nunca porta aberta |

## Acrescentar um serviço

1. Copie um serviço parecido para `platform/<serviço>/` ou `apps/<produto>/production/<serviço>/`.
2. Registre a porta em `docs/padroes.md` (antes de criar o compose, para não repetir porta).
3. Se for da plataforma, acrescente-o em `docs/diagrama.md`: o `validate.sh` reprova um serviço que não consta nele.
4. Rode `scripts/validate.sh` até aparecer `OK`.
5. Adicione uma linha em `services.list`.
6. Na VPS: `git pull && scripts/up.sh platform/<serviço>`. Sem argumento, o `up.sh` percorre todos os serviços da lista; em um servidor novo, passe sempre a pasta.

Um serviço por vez: só adicione o próximo quando o anterior estiver estável.

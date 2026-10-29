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
| Todo serviço | `restart: unless-stopped`, `healthcheck`, `no-new-privileges`, logs com rotação, rótulos `app.*` |
| Imagens | sempre versionadas; apps com tag imutável (sha do commit) |
| Segredos | `.env` na VPS (600), gerados lá, fora do Git |

## Acrescentar um serviço

1. Copie um serviço parecido para `platform/<serviço>/` ou `apps/<produto>/production/<serviço>/`.
2. Registre a porta em `docs/padroes.md`.
3. Rode `scripts/validate.sh`.
4. Adicione uma linha em `services.list`.
5. Na VPS: `git pull && scripts/up.sh`.

Um serviço por vez: só adicione o próximo quando o anterior estiver estável.

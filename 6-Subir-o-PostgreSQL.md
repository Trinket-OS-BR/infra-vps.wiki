# 6. Subir o PostgreSQL

## 6.1 Segredo (só na VPS)

A senha de administração é gerada aqui e nunca aparece em chat ou no Git.

```bash
cd /srv/infra-vps
cp platform/postgres/.env.example platform/postgres/.env
sed -i "s/^POSTGRES_PASSWORD=.*/POSTGRES_PASSWORD=$(openssl rand -hex 24)/" platform/postgres/.env
chmod 600 platform/postgres/.env
```

Guarde uma cópia no gerenciador de senhas (leia o arquivo no terminal; não cole em lugar nenhum).

## 6.2 Validar e subir

```bash
scripts/validate.sh
scripts/up.sh platform/postgres
```

- `validate.sh` confere o `compose.yaml` contra os padrões (limites, healthcheck, logs, sem porta no host...).
- `up.sh platform/postgres` sobe **só** esta pasta. Sem argumento, o `up.sh` percorre todos os serviços de `services.list` (proxy, Redis etc.), o que não é o que se quer numa VPS recém-criada.
- `up.sh` cria a rede interna `data`, baixa `postgres:16-alpine`, sobe o contêiner `platform-postgres` e **espera ficar healthy**.

## 6.3 Verificar

```bash
docker ps --format '{{.Names}}\t{{.Status}}'
docker exec platform-postgres pg_isready -p 4130
docker stats --no-stream platform-postgres
```

**Verificação:** `platform-postgres` aparece como `healthy`, `pg_isready` responde `accepting connections` e a memória fica abaixo do limite de 1 GB. A porta 4130 é **interna**: não aparece em `ss -tlnp` no host.

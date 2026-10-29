# 4. Docker

Instale o Docker (pelo assistente do provedor ou pelo guia oficial). Confira:

```bash
docker --version
docker compose version
docker ps
```

**Verificação:** as versões aparecem e `docker ps` roda **sem `sudo`** (o usuário `deploy` está no grupo `docker`). A lista começa vazia.

Se `docker ps` negar permissão, o grupo ainda não foi aplicado: saia e entre de novo na sessão SSH.

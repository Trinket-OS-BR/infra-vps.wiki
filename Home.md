<div align="center">
<img src="https://raw.githubusercontent.com/Trinket-OS-BR/infra-vps/main/assets/icon.svg" alt="Infra VPS" width="120"/>

# Infra VPS: passo a passo

**Da VPS vazia ao PostgreSQL no ar, com a receita no Git.**
</div>

Esta Wiki explica, na ordem, como montar uma VPS de produção com a receita deste repositório. Cada página termina com uma **verificação**: só siga para a próxima depois que ela passar.

## Visão geral

```
Seu computador ──ssh (chave)──► VPS (usuário deploy)
                                  │
                                  ├─ Docker + Compose
                                  └─ /srv/infra-vps  ◄── git clone / git pull
                                        ├─ platform/postgres  (rede interna `data`)
                                        ├─ platform/proxy     (Caddy: 80/443, HTTPS automático)
                                        ├─ apps/<produto>/production/web  (rede `proxy` + `data`)
                                        └─ services.list → scripts/up.sh
```

| Etapa | Página |
|---|---|
| 1 | [Preparar a VPS](1-Preparar-a-VPS) |
| 2 | [Acesso seguro por SSH](2-Acesso-seguro-por-SSH) |
| 3 | [Firewall e proteção](3-Firewall-e-protecao) |
| 4 | [Docker](4-Docker) |
| 5 | [Clonar a receita](5-Clonar-a-receita) |
| 6 | [Subir o PostgreSQL](6-Subir-o-PostgreSQL) |
| 7 | [Criar o banco de um produto](7-Criar-o-banco-de-um-produto) |
| 8 | [Backup e restauração](8-Backup-e-restauracao) |
| 9 | [Padrões da plataforma](9-Padroes-da-plataforma) |
| 10 | [Proxy e HTTPS (Caddy)](10-Proxy-e-HTTPS) |
| 11 | [Publicar um app e virar o DNS](11-Publicar-um-app-e-virar-o-DNS) |
| 12 | [Deploy de um app com CI/CD](12-Deploy-de-um-app-com-CI-CD) |
| 13 | [Acessar o banco pelo DBeaver](13-Acessar-o-banco-pelo-DBeaver) |
| 14 | [Decisões técnicas](14-Decisoes-tecnicas) |
| 15 | [Diagrama da plataforma](15-Diagrama-da-plataforma) |
| 16 | [Redis compartilhado](16-Redis-compartilhado) |
| 17 | [RabbitMQ com STOMP](17-RabbitMQ-com-STOMP) |
| 18 | [Observabilidade com OpenObserve](18-Observabilidade-com-OpenObserve) |
| 19 | [Migrar uma API Spring para a plataforma](19-Migrar-uma-API-Spring-para-a-plataforma) |
| apoio | [Backup: processo em produção](Backup-processo-em-producao) · [Migrar um backup existente](Migrar-um-backup-existente) · [Recuperar o acesso](Recuperar-o-acesso) · [Problemas comuns](Problemas-comuns) |

## Regras que valem para tudo

- **Nada de segredo no Git, em chat ou em capturas de tela.** Senhas são geradas na VPS e ficam em arquivos com permissão 600.
- Este repositório e esta Wiki são **públicos**: use marcadores como `<IP-DA-VPS>` e nunca valores reais, nem dados pessoais, do provedor ou da máquina.
- **Um serviço por vez.** O próximo só entra depois que o anterior estiver *healthy*.
- Antes de fechar uma sessão SSH que alterou o acesso, teste o login em **outro terminal**.

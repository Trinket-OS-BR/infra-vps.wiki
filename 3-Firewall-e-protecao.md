# 3. Firewall e proteção

## 3.1 UFW

O **UFW** é uma interface simples sobre o **iptables** (o firewall do kernel). Para SSH, web e contêineres, ele basta.

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80,443/tcp
sudo ufw enable
sudo ufw status verbose
```

**Verificação:** `Status: active`, entrada negada por padrão e liberadas só 22/tcp e 80,443/tcp (IPv4 e IPv6).

## 3.2 O Docker ignora o UFW

O Docker escreve regras próprias no iptables, avaliadas **antes** das do UFW. Uma porta publicada com `-p 8080:80` fica acessível de fora mesmo com o UFW bloqueando a 8080. Por isso, nesta plataforma:

- **só o proxy publica portas** (80 e 443); aplicações usam `expose`;
- bancos ficam em uma rede Docker **interna**, sem porta no host;
- para depuração, publique só em loopback (`127.0.0.1:porta`) e remova depois.

## 3.3 Fail2ban

Bane IPs com falhas reais de login SSH.

```bash
sudo apt install -y fail2ban
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

**Verificação:** a jail `sshd` aparece ativa. Errar a passphrase da chave (conferida localmente) ou a senha do `sudo` **não** conta como falha.

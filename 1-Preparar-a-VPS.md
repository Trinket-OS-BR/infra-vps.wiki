# 1. Preparar a VPS

Servidor de referência: Ubuntu LTS em uma VPS de provedor comum. No seu computador, os comandos usam o **Git Bash** (Windows). No Bash o diretório pessoal é `~`; `$env:USERPROFILE` é sintaxe de PowerShell e não funciona ali.

## 1.1 Senha forte do root

Gere localmente, sem passar por chat. PowerShell (24 caracteres aleatórios):

```powershell
-join ((48..57)+(65..90)+(97..122)+(33,35,37,43,45,61,63,64,94) | Get-Random -Count 24 | ForEach-Object {[char]$_})
```

Guarde em um gerenciador de senhas. Depois da chave SSH, a senha só serve para o console web do provedor e para emergências.

## 1.2 Criar a VPS

No assistente do provedor, ative o scanner de malware, se houver. O gerenciador Docker do painel é opcional: a receita deste repositório manda, o painel só serve para visualizar.

## 1.3 Atualizar o sistema

```bash
apt update && apt upgrade -y
reboot
```

Se aparecer "Pending kernel upgrade", o `reboot` carrega o kernel novo. Depois reconecte e confira com `uname -r`.

**Verificação:** `uname -r` mostra o kernel novo e o SSH volta a conectar.

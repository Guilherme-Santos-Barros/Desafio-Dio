# Desafio DIO: Ataques de Força Bruta com Kali Linux e Medusa

## 📋 Introdução
Este projeto documenta a implementação prática de ataques de força bruta simulados em ambiente controlado usando **Kali Linux** como máquina atacante e **Metasploitable 2** + **DVWA** como alvos vulneráveis. O objetivo é demonstrar compreensão de ataques em serviços FTP, formulários web (DVWA) e SMB, além de medidas de mitigação. Tudo executado em VMs isoladas no VirtualBox com rede **host-only** para segurança.

**⚠️ Aviso Ético:** Este é um laboratório educacional. Nunca use em sistemas reais sem autorização explícita.

## 🛠️ Configuração do Ambiente
1. **VirtualBox**: Crie rede host-only (ex: 192.168.56.0/24).
2. **VM Kali Linux** (atacante): IP 192.168.56.100, 4GB RAM.
3. **VM Metasploitable 2** (alvo): IP 192.168.56.101. Credenciais padrão: `msfadmin/msfadmin`.
4. **DVWA**: Instalado no Metasploitable via Apache (acesso: http://192.168.56.101/dvwa). Login: `admin/password`. Nível de segurança: "Low".

**Verificação de conectividade:**

Saída esperada: FTP (21), SMB (445), HTTP (80) abertos.[image:1]

## 🔨 Ataques Simulados com Medusa

### 1. Força Bruta em FTP (Porta 21)
Wordlist simples criada: `users.txt` (root, msfadmin, admin) e `pass.txt` (password, msfadmin, 123456).

**Comando:**

**Resultado:** Acesso com `root:msfadmin` em ~5 tentativas. Validação: login via `ftp 192.168.56.101`.[image:2]

### 2. Força Bruta em Formulário Web (DVWA)
Alvo: http://192.168.56.101/dvwa/vulnerabilities/brute/. Automação com Medusa em HTTP POST.

**Comando:**

**Resultado:** Senha `password` crackeada. Captura mostra login bem-sucedido.[image:3]

### 3. Password Spraying em SMB (Porta 445)
Enumeração de usuários com `enum4linux`, depois spraying com wordlist.

**Enumeração:**

Usuários: msfadmin, root.

**Spraying com Medusa:**

**Resultado:** Acesso via `smbclient //192.168.56.101/msfadmin -U msfadmin%msfadmin`.[image:4]

## 🛡️ Medidas de Mitigação
- **Fail2Ban**: Bloqueia IPs após 3 falhas.
- **Senhas fortes**: Mín. 12 chars, com símbolos (ex: use `pwgen`).
- **2FA/MFA**: Em todos os serviços.
- **Rate Limiting**: No Apache/Nginx para web.
- **Atualizações**: Patch services vulneráveis no Metasploitable.
- **WAF**: ModSecurity para bloquear brute-force.

## 📁 Arquivos do Repositório
- `wordlists/users.txt`
- `wordlists/pass.txt`

## 📈 Reflexões e Aprendizado
Aprendi que brute-force é viável contra wordlists fracas e sem rate-limit. Medusa é rápido e modular. Em cenários reais, defensas como CAPTCHA e honeypots são essenciais. Próximos passos: testar Hydra e John the Ripper.

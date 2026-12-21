# Auditoria de Segurança e Simulação de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido para o desafio da **DIO (Digital Innovation One)**, demonstrando a configuração de um laboratório controlado com **Kali Linux** e **Metasploitable 2 / DVWA**, a execução de ataques simulados com a ferramenta **Medusa** (FTP, Formulário Web e SMB) e a proposição de medidas de mitigação.

> [!WARNING]
> **Aviso Legal e Ético:** Todas as técnicas, comandos e wordlists documentados neste repositório destinam-se exclusivamente a fins educacionais e de auditoria em **ambientes controlados e autorizados** (máquinas virtuais locais isoladas). Nunca execute testes de intrusão em sistemas sem autorização explícita.

---

## Objetivos de Aprendizagem

- Compreender o funcionamento de ataques de força bruta e *password spraying* em diferentes protocolos e aplicações (**FTP**, **HTTP/Web** e **SMB**).
- Utilizar o **Kali Linux** e o **Medusa** para validar a resistência de credenciais em ambiente controlado.
- Documentar cenários técnicos de forma clara, reproduzível e estruturada.
- Identificar vulnerabilidades comuns de autenticação e propor controles de mitigação eficazes.

---

## 1. Arquitetura do Ambiente (Laboratório)

O laboratório foi estruturado no **VirtualBox** utilizando duas máquinas virtuais conectadas por uma rede **Host-Only (Apenas Hospedeiro)**, garantindo isolamento total da internet e da rede local física.

```mermaid
flowchart LR
    K["Kali Linux (Atacante)\nEx.: 192.168.56.101"] -->|"Rede Host-Only (vboxnet0)\nFTP (21) / HTTP (80) / SMB (445)"| M["Metasploitable 2 + DVWA (Alvo)\nEx.: 192.168.56.102"]
```

### Configuração Recomendada no VirtualBox

1. **Criar/Verificar Rede Host-Only:** Em *Arquivo > Gerenciador de Redes de Hospedeiro*, habilitar uma interface (ex.: `vboxnet0` com faixa `192.168.56.0/24`).
2. **VM 1 — Kali Linux:** Adaptador de rede configurado como **Placa apenas de hospedeiro (Host-Only Adapter)**.
3. **VM 2 — Metasploitable 2:** Adaptador de rede na mesma rede **Host-Only**.
4. **Validação de Conectividade:** No Kali Linux, confirmar o IP do alvo e testar conectividade e portas abertas:

```bash
ping -c 3 192.168.56.102
nmap -sV -p 21,80,445 192.168.56.102
```

---

## 2. Preparação das Wordlists

Para manter o laboratório ágil e didático, foram criadas wordlists enxutas na pasta [`wordlists/`](wordlists/):

- [`wordlists/users.txt`](wordlists/users.txt): lista de possíveis nomes de usuário comuns em ambientes de teste (`msfadmin`, `admin`, `user`, `service`, `root`, etc.).
- [`wordlists/passwords.txt`](wordlists/passwords.txt): lista de senhas fracas e padrões comuns (`123456`, `admin`, `password`, `msfadmin`, `toor`, etc.).

> Em auditorias reais ou testes mais amplos no Kali Linux, costuma-se utilizar listas como `/usr/share/wordlists/rockyou.txt` ou listas da coleção **SecLists**.

---

## 3. Cenários de Ataque Simulados

### Cenário 1: Força Bruta em FTP

O serviço **FTP (porta 21)** no Metasploitable 2 (`vsftpd`) aceita autenticação por usuário e senha em texto claro, sem bloqueio nativo por tentativas.

#### Execução com Medusa

```bash
medusa -h 192.168.56.102 -U wordlists/users.txt -P wordlists/passwords.txt -M ftp -t 4
```

**Parâmetros principais:**
- `-h`: endereço IP do alvo.
- `-U`: arquivo com a lista de usuários.
- `-P`: arquivo com a lista de senhas.
- `-M ftp`: módulo do serviço FTP.
- `-t 4`: número de threads simultâneas.

#### Validação do Acesso

Ao identificar uma combinação válida (como `msfadmin:msfadmin`), validamos o acesso conectando diretamente ao serviço:

```bash
ftp 192.168.56.102
```

Após informar usuário e senha descobertos, comandos como `ls` e `pwd` confirmam a sessão autenticada.

---

### Cenário 2: Automação de Tentativas em Formulário Web (DVWA)

O **DVWA (Damn Vulnerable Web Application)**, disponível no Metasploitable 2 em `http://192.168.56.102/dvwa`, possui um módulo específico de *Brute Force* e uma tela de login via formulário HTTP (`POST` ou `GET`, dependendo da página/nível).

#### Passo a Passo

1. Acessar `http://192.168.56.102/dvwa` no navegador do Kali Linux.
2. Fazer login inicial no DVWA (credenciais padrão de laboratório: `admin` / `password`) e copiar o cookie de sessão (`PHPSESSID` e `security=low`) via DevTools (`F12`).
3. Inspecionar os parâmetros do formulário de login (ex.: `username`, `password`, `Login`) e a mensagem de erro retornada quando a senha está incorreta (ex.: `"Username and/or password incorrect."`).

#### Execução com Medusa (`web-form`)

```bash
medusa -h 192.168.56.102 -U wordlists/users.txt -P wordlists/passwords.txt \
  -M web-form -m FORM:"/dvwa/login.php" \
  -m DENY-SIGNAL:"Login failed" \
  -m FORM-DATA:"post?username=&password=&Login=Login" \
  -t 4
```

> [!NOTE]
> Em formulários protegidos por sessão ou token anti-CSRF (como nos níveis *Medium* e *High* do DVWA), o módulo `web-form` simples do Medusa encontra limitações, exigindo ferramentas que renovem cookies/tokens a cada requisição (como *Burp Suite Intruder*, *Hydra* com parâmetros customizados ou scripts em Python com `requests`). Esse comportamento reforça na prática a eficácia de tokens CSRF e *rate limiting*.

#### Validação do Acesso

Testar a credencial encontrada diretamente no navegador em `http://192.168.56.102/dvwa/login.php` e confirmar o redirecionamento para o painel autenticado.

---

### Cenário 3: Enumeração de Usuários e Password Spraying em SMB

O protocolo **SMB (porta 445)** permite compartilhamento de arquivos e autenticação em rede. Em vez de testar milhares de senhas para um único usuário (o que gera bloqueio rápido em ambientes reais), o **Password Spraying** testa **uma única senha comum contra vários usuários**.

#### Etapa 1 — Enumeração de Usuários

Antes do ataque, enumeramos os usuários válidos expostos pelo serviço Samba do Metasploitable 2:

```bash
enum4linux -U 192.168.56.102
```

Alternativamente, via Nmap:

```bash
nmap --script smb-enum-users -p 445 192.168.56.102
```

Os usuários válidos encontrados são salvos ou conferidos em [`wordlists/users.txt`](wordlists/users.txt).

#### Etapa 2 — Password Spraying com Medusa (`smbnt`)

```bash
medusa -h 192.168.56.102 -U wordlists/users.txt -p msfadmin -M smbnt -t 4
```

*(O parâmetro `-p` em minúsculo testa uma senha única contra toda a lista `-U`.)*

#### Validação do Acesso

Com a credencial validada, listamos os compartilhamentos disponíveis usando `smbclient`:

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

---

## 4. Medidas de Mitigação e Prevenção

Um resumo das principais defesas para os cenários testados está listado abaixo. O detalhamento completo com exemplos de configuração encontra-se em [`docs/mitigacoes.md`](docs/mitigacoes.md).

| Serviço / Vetor | Vulnerabilidade Explorada | Principais Mitigações |
| :--- | :--- | :--- |
| **FTP (21)** | Credenciais em texto claro, sem limite de tentativas | Migrar para **SFTP/FTPS**, desabilitar login anônimo, aplicar **Fail2ban** e restringir por firewall |
| **Web / DVWA (80)** | Ausência de *rate limit*, CAPTCHA e mensagens genéricas | Implementar **rate limiting**, **CAPTCHA**, bloqueio progressivo, **tokens CSRF** e mensagens genéricas de erro |
| **SMB (445)** | Enumeração anônima (*null session*) e senhas fracas | Desativar **SMBv1**, restringir acesso anônimo (`restrict anonymous = 2`), exigir **SMB Signing** e monitorar *spraying* |
| **Geral** | Reutilização e baixa complexidade de senhas | Política de senhas fortes, **MFA**, bloqueio temporário de conta e centralização de logs (**SIEM**) |

---

## 5. Estrutura do Repositório

```text
.
├── README.md                 # Documentação principal do projeto
├── docs/
│   └── mitigacoes.md         # Guia detalhado de hardening e prevenção
├── scripts/
│   └── lab-checks.sh         # Script auxiliar para checagem de rede/portas no Kali
└── wordlists/
    ├── users.txt             # Wordlist de usuários para laboratório
    └── passwords.txt         # Wordlist de senhas para laboratório
```

---

## Referências

- [Medusa Parallel Network Login Auditor](https://github.com/jmk-foofus/medusa)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Blocking Brute Force Attacks](https://owasp.org/www-community/controls/Blocking_Brute_Force_Attacks)
- [Metasploitable 2 Exploitability Guide](https://docs.rapid7.com/metasploit/metasploitable-2-exploitability-guide/)

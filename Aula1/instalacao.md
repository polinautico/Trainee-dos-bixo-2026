# Anexo — Instalação do Git e Configuração do GitHub

Guia para Windows, macOS e Linux.

---

## 1. Instalar o Git

### Windows

1. Acesse https://git-scm.com/download/win
2. Baixe o instalador (64-bit)
3. Execute e avance com as opções padrão, **exceto**:
   - Em **"Choosing the default editor"**: selecione **Visual Studio Code** (se já instalado) ou **Nano**
   - Em **"Adjusting your PATH environment"**: mantenha **"Git from the command line and also from 3rd-party software"**
   - Em **"Configuring line ending conversions"**: selecione **"Checkout Windows-style, commit Unix-style"**
4. Finalize a instalação

Abra o **PowerShell** ou **Git Bash** e verifique:

```bash
git --version
```

> Git Bash é um terminal que vem junto com o Git no Windows e entende comandos Unix. Recomendamos usá-lo no lugar do PowerShell para comandos Git.

---

### macOS

**Opção A — Xcode Command Line Tools** (mais simples, sem instalação extra):

Abra o Terminal e rode:

```bash
git --version
```

Se o Git não estiver instalado, o macOS vai oferecer instalar automaticamente. Aceite.

**Opção B — Homebrew** (recomendado se já usar Homebrew):

```bash
brew install git
```

Verifique:

```bash
git --version
```

---

### Linux

**Ubuntu / Debian / Linux Mint:**

```bash
sudo apt update
sudo apt install git
```

**Fedora / RHEL / CentOS:**

```bash
sudo dnf install git
```

**Arch Linux / Manjaro:**

```bash
sudo pacman -S git
```

Verifique:

```bash
git --version
```

---

## 2. Configuração inicial (todos os sistemas)

Feito uma vez, vale para todos os repositórios:

```bash
git config --global user.name "Seu Nome Completo"
git config --global user.email "seu@email.com"
```

Use o mesmo email da sua conta do GitHub.

Confirme que salvou:

```bash
git config --global --list
```

---

## 3. Criar conta no GitHub

1. Acesse https://github.com
2. Clique em **Sign up**
3. Preencha email, senha e username
4. Verifique o email recebido
5. Pronto — conta criada

---

## 4. Autenticação com o GitHub

O GitHub não aceita mais senha simples para operações Git. Há duas opções: **SSH** (recomendada pela equipe) ou **HTTPS com token**.

---

### Opção A — SSH (recomendada)

SSH usa um par de chaves criptográficas: você guarda a chave privada na sua máquina e coloca a chave pública no GitHub. Após configurar, nunca mais precisa digitar senha.

#### 4A.1 — Gerar o par de chaves

```bash
ssh-keygen -t ed25519 -C "seu@email.com"
```

Quando perguntar onde salvar, pressione **Enter** para aceitar o caminho padrão.

Quando perguntar a senha (passphrase), pode deixar em branco pressionando **Enter** (menos seguro, porém mais prático para estudos).

#### 4A.2 — Copiar a chave pública

**Windows (Git Bash):**
```bash
cat ~/.ssh/id_ed25519.pub
```

**macOS:**
```bash
pbcopy < ~/.ssh/id_ed25519.pub
```

**Linux:**
```bash
cat ~/.ssh/id_ed25519.pub
```

Copie toda a saída — começa com `ssh-ed25519` e termina com seu email.

#### 4A.3 — Adicionar ao GitHub

1. Acesse https://github.com/settings/keys
2. Clique em **New SSH key**
3. Dê um nome (ex: `notebook-pessoal`)
4. Cole a chave copiada no campo **Key**
5. Clique em **Add SSH key**

#### 4A.4 — Testar a conexão

```bash
ssh -T git@github.com
```

Resposta esperada:

```
Hi seu-usuario! You've successfully authenticated, but GitHub does not provide shell access.
```

#### 4A.5 — Clonar com SSH

Use a URL SSH do repositório (não HTTPS):

```bash
git clone git@github.com:polinautico/Trainee-dos-bixo-2026.git
```

---

### Opção B — HTTPS com Personal Access Token

Use se não quiser configurar SSH agora. Menos prático no dia a dia.

#### 4B.1 — Gerar o token

1. Acesse https://github.com/settings/tokens
2. Clique em **Generate new token (classic)**
3. Dê um nome ao token (ex: `trainee-2026`)
4. Defina expiração de **90 days**
5. Marque o escopo **repo** (acesso completo a repositórios)
6. Clique em **Generate token**
7. **Copie o token agora** — ele não aparece novamente

#### 4B.2 — Usar o token

Ao clonar ou fazer push pela primeira vez, o Git vai pedir login:

- **Username:** seu username do GitHub
- **Password:** cole o token (não sua senha do GitHub)

#### 4B.3 — Salvar credenciais (opcional)

Para não precisar digitar toda vez:

**Windows:**
```bash
git config --global credential.helper manager
```

**macOS:**
```bash
git config --global credential.helper osxkeychain
```

**Linux:**
```bash
git config --global credential.helper store
```

> `store` salva em texto plano em `~/.git-credentials`. Em Linux, prefira `cache` (mantém em memória por 15 minutos) se segurança for preocupação.

---

## 5. Instalar o VS Code

Necessário para as próximas aulas (PlatformIO, edição de código).

### Windows / macOS
Acesse https://code.visualstudio.com/, baixe e instale normalmente.

### Linux (Ubuntu/Debian)
```bash
sudo snap install code --classic
```

Ou baixe o `.deb` direto de https://code.visualstudio.com/download e instale:

```bash
sudo dpkg -i code_*.deb
```

---

## 6. Verificação Final

Rode todos os comandos abaixo. Se algum falhar, volte à seção correspondente:

```bash
git --version
git config --global user.name
git config --global user.email
ssh -T git@github.com      # se configurou SSH
```

Saída esperada:

```
git version 2.x.x
Seu Nome Completo
seu@email.com
Hi seu-usuario! You've successfully authenticated...
```

Se chegou até aqui com tudo verde, está pronto para a Aula 1.

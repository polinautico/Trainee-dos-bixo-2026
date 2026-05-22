# Instruções para gerar a apresentação no Gamma.ai

## Como usar

1. Acesse https://gamma.app
2. Clique em **New** → **Generate**
3. Selecione **Paste in text**
4. Cole o bloco de texto da seção **"COLAR NO GAMMA"** abaixo
5. Tema sugerido: escolha um tema escuro/profissional (ex: **Dusk**, **Obsidian** ou **Navy**)
6. Gere e ajuste os slides conforme as instruções de imagem de cada card

---

## Configurações antes de gerar

- **Idioma:** Português
- **Tom:** Educacional, direto, técnico mas acessível
- **Tamanho:** 20 slides
- **Formato:** Widescreen 16:9

---

## COLAR NO GAMMA

---

# Aula 1 — Git e GitHub
## Trainee Elétrica & Embarcados · Poli Náutico 2026

---

# O Problema

Você e 4 pessoas editam o mesmo arquivo de código. No final do dia, como juntam tudo?

- `codigo_final.cpp`
- `codigo_final_v2.cpp`
- `codigo_final_ESSE_AQUI.cpp`
- Quem tem a versão certa?
- Um sobrescreve o trabalho do outro

**Sem controle de versão, projetos em equipe viram caos.**

---

# Git e GitHub — qual a diferença?

**Git**
- Ferramenta de controle de versão
- Roda na sua máquina
- Rastreia cada mudança, sabe quem fez o quê e quando

**GitHub**
- Onde o repositório fica na nuvem
- Facilita colaboração entre a equipe
- É o "Google Drive" do código — mas muito mais poderoso

---

# A História do Git

Em 2002 o kernel Linux usava o **BitKeeper** — uma ferramenta proprietária. Em 2005 a licença gratuita foi revogada.

**Linus Torvalds** decidiu criar a própria ferramenta. Requisitos:
- Velocidade — operações locais, sem depender de rede
- Suporte a desenvolvimento massivamente paralelo
- Totalmente distribuído

**Em 7 dias:** protótipo funcional
**Em 2 semanas:** gerenciando o kernel Linux

> *"I'm an egotistical bastard, and I name all my projects after myself. First Linux, now Git."* — Linus Torvalds

---

# Git Centralizado vs. Distribuído

**Centralizado (SVN — o antigo)**
- Existe um servidor central
- Se o servidor cair → ninguém trabalha
- Histórico pode ser perdido

**Distribuído (Git — o atual)**
- Cada dev tem o histórico **completo**
- GitHub é apenas um espelho conveniente
- Sem ponto único de falha

**Hoje: Git tem 94% do mercado de controle de versão**

---

# Conceitos Fundamentais

| Conceito | O que é |
|----------|---------|
| **Repositório** | Pasta do projeto com todo o histórico |
| **Commit** | Um "salvo" com mensagem descritiva |
| **Branch** | Linha paralela — sua cópia isolada |
| **Merge** | Juntar uma branch de volta à principal |
| **Pull Request** | Pedido formal de merge com revisão |
| **Clone** | Baixar o repositório para sua máquina |
| **Push / Pull** | Enviar / receber do GitHub |

---

# Os Três Estados

Todo arquivo no Git vive em um de três estados:

**Working Directory**
→ arquivo modificado, ainda não rastreado

**Staging Area**
→ marcado para entrar no próximo commit (`git add`)

**Repository**
→ commit salvo permanentemente no histórico (`git commit`)

O fluxo é sempre:
**editar → git add → git commit**

`git add` não salva nada — apenas prepara o que vai entrar no commit.

---

# Commits são Snapshots

Sistemas antigos (SVN) guardam apenas *diferenças* entre versões.

**O Git guarda uma foto completa de todos os arquivos a cada commit.**

- Se um arquivo não mudou → Git guarda apenas um ponteiro para a versão anterior
- Resultado: navegação no histórico extremamente rápida
- Cada commit tem: hash único, autor, data, mensagem e snapshot completo

---

# Branches são Ponteiros Leves

No SVN, criar uma branch copiava todos os arquivos — lento e caro.

**No Git, uma branch é apenas um ponteiro para um commit.**
- Criar uma branch = criar um arquivo de texto com 40 caracteres
- É instantâneo
- Ocupa quase zero espaço

**Por que isso importa?**
→ Criar uma branch para cada feature vira hábito natural
→ Experimentos sem medo de quebrar o projeto principal

---

# HEAD — onde você está agora

`HEAD` é um ponteiro especial que indica qual branch você está usando.

Ao rodar `git checkout -b minha-branch`:
1. Git cria novo ponteiro `minha-branch` no commit atual
2. Move o `HEAD` para apontar para essa branch
3. Novos commits avançam `minha-branch`
4. A `main` fica onde estava — intocada

---

# Merge e Conflitos

Quando o trabalho está pronto, você junta a branch de volta à `main`.

O Git cria um **commit de merge** com dois pais — ele conhece a história das duas branches.

**Conflito:** duas pessoas editam a mesma linha em branches diferentes.

```
<<<<<<< HEAD (sua branch)
tensao = analogRead(A0) * 5.0 / 1023.0;
=======
tensao = analogRead(A0) * 3.3 / 1023.0;
>>>>>>> main
```

Você edita manualmente e escolhe qual versão manter.
**Conflitos são normais — não entre em pânico.**

---

# Instalação — Windows

1. Baixe em **git-scm.com/download/win**
2. Execute o instalador. Atenção às opções:
   - Editor padrão: **Visual Studio Code** ou Nano
   - PATH: **Git from the command line and also from 3rd-party software**
   - Line endings: **Checkout Windows-style, commit Unix-style**
3. Abra o **Git Bash** e verifique:

```bash
git --version
```

> Use o **Git Bash** (não o PowerShell) para todos os comandos Git

---

# Instalação — macOS e Linux

**macOS**
```bash
# Opção A: rode no Terminal — macOS instala automaticamente
git --version

# Opção B: Homebrew
brew install git
```

**Linux (Ubuntu/Debian)**
```bash
sudo apt update && sudo apt install git
```

**Linux (Arch/Manjaro)**
```bash
sudo pacman -S git
```

---

# Configuração e Autenticação

**Configurar identidade (uma vez só):**
```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
```

**Autenticação via SSH (recomendado):**
```bash
# 1. Gerar chaves
ssh-keygen -t ed25519 -C "seu@email.com"

# 2. Copiar chave pública
cat ~/.ssh/id_ed25519.pub

# 3. Colar em github.com/settings/keys

# 4. Testar
ssh -T git@github.com
```

---

# O Fluxo de Trabalho

**Nunca trabalhe direto na `main` — ela é a versão estável.**

```
main ─────────────────────────────────► main (estável)
        │                      │
        └── seu-nome ── PR ────┘
```

**Passo a passo:**
1. `git clone` — baixar o repositório
2. `git checkout -b seu-nome` — criar sua branch
3. Criar / editar arquivos
4. `git add` + `git commit` — salvar mudanças
5. `git push` — enviar para o GitHub
6. Abrir **Pull Request** no GitHub

---

# git clone e git checkout

**Clonar o repositório:**
```bash
git clone https://github.com/polinautico/Trainee-dos-bixo-2026.git
cd Trainee-dos-bixo-2026
```

**Ver e criar branches:**
```bash
git branch               # listar (* = atual)
git checkout -b seu-nome # criar e entrar na sua branch
git branch               # confirmar que mudou
```

Use seu nome em letras minúsculas sem espaços.
Exemplo: `joao-silva`

---

# git add e git commit

**Ver o que mudou:**
```bash
git status    # vermelho = não rastreado, verde = staging
```

**Adicionar ao staging:**
```bash
git add Aula1/seu-nome/apresentacao.md
```

**Salvar com commit:**
```bash
git commit -m "[Aula 1] Apresentação - Seu Nome"
```

> Mensagens de commit descritivas são obrigatórias na equipe.
> "update" é inútil. "[Aula 1] Apresentação - João Silva" é útil.

---

# git push e Pull Request

**Enviar para o GitHub:**
```bash
git push origin seu-nome
```

**Abrir o Pull Request:**
1. Acesse github.com/polinautico/Trainee-dos-bixo-2026
2. Clique no banner amarelo → **"Compare & pull request"**
3. Título: `[Aula 1] Apresentação - Seu Nome`
4. Escreva 2–3 linhas sobre você na descrição
5. Clique em **"Create pull request"**

Um membro da equipe vai revisar e fazer o merge.

---

# Referência Rápida

```bash
git status                     # ver estado atual
git branch                     # listar branches
git checkout -b nome-branch    # criar e entrar em nova branch
git add arquivo                # adicionar ao staging
git add .                      # adicionar tudo
git commit -m "mensagem"       # criar commit
git push origin nome-branch    # enviar ao GitHub
git pull origin main           # baixar atualizações
git log --oneline              # histórico resumido
git diff                       # ver mudanças
```

---

# Boas Práticas da Equipe

- **Uma feature por branch** — não misture coisas no mesmo PR
- **Commits pequenos e frequentes** — melhor que um gigante no final
- **Mensagens descritivas** — escreva para quem vai ler daqui a 6 meses
- **Nunca force push na main** — converse com a equipe antes
- **Revise PRs dos colegas** — code review é onde mais se aprende
- **Sua pasta, sua responsabilidade** — trabalhe dentro de `Aula1/seu-nome/`

---

# Missão da Aula 1

1. Instalar Git e criar conta no GitHub
2. Configurar SSH
3. `git clone` do repositório Trainee-dos-bixo-2026
4. `git checkout -b seu-nome`
5. Criar `Aula1/seu-nome/apresentacao.md` com o template
6. `git add Aula1/seu-nome/apresentacao.md`
7. `git commit -m "[Aula 1] Apresentação - Seu Nome"`
8. `git push origin seu-nome`
9. Abrir PR no GitHub

## Entregável
**Pull Request aberto no GitHub com seu arquivo `apresentacao.md`, aguardando review.**

---

## FIM DO BLOCO PARA COLAR

---

## Instruções de imagem por slide (ajustar após gerar)

Após o Gamma gerar os slides, substitua ou adicione as imagens indicadas abaixo.
As imagens do Pro Git book são públicas e podem ser inseridas pela URL diretamente no Gamma.

| Slide | Imagem sugerida | URL ou descrição |
|-------|----------------|------------------|
| **O Problema** | Foto de pasta bagunçada com arquivos duplicados | Buscar "messy files folder" no Unsplash ou usar ícone de pastas no Gamma |
| **Git vs GitHub** | Logo do Git (laranja) + logo do GitHub (octocat) | Inserir via upload ou busca de ícones no Gamma |
| **História do Git** | Foto de Linus Torvalds | Buscar "Linus Torvalds" — use foto da Wikipedia (domínio público) |
| **Centralizado vs Distribuído** | Diagrama de rede centralizada vs descentralizada | Gerar com a ferramenta de diagrama do Gamma, ou usar ícone de servidor |
| **Os Três Estados** | Diagrama oficial do Pro Git book | `https://git-scm.com/book/en/v2/images/areas.png` |
| **Commits são Snapshots** | Diagrama de snapshots do Pro Git book | `https://git-scm.com/book/en/v2/images/snapshots.png` |
| **Branches são Ponteiros** | Diagrama de branch do Pro Git book | `https://git-scm.com/book/en/v2/images/branch-and-history.png` |
| **HEAD** | Diagrama de HEAD do Pro Git book | `https://git-scm.com/book/en/v2/images/head-to-testing.png` |
| **Merge e Conflitos** | Diagrama de merge do Pro Git book | `https://git-scm.com/book/en/v2/images/basic-merging-2.png` |
| **Instalação Windows** | Screenshot do instalador do Git ou logo do Git Bash | Buscar "git bash windows" no Google Imagens |
| **Fluxo de Trabalho** | Diagrama de branches em linha do tempo | Gerar com ferramenta de diagrama do Gamma |
| **git push e PR** | Screenshot de um Pull Request aberto no GitHub | Buscar "github pull request" no Google Imagens |
| **Missão** | Ícone de foguete ou checklist | Usar ícone nativo do Gamma |

---

## Dicas de design no Gamma

- **Slides de código:** use o bloco de código nativo do Gamma (ícone `</>`) — ele formata automaticamente com syntax highlighting
- **Slides de tabela:** o Gamma converte markdown tables automaticamente
- **Cor de destaque:** use uma cor consistente para os comandos Git em todos os slides (sugestão: laranja `#F05133` — a cor oficial do Git)
- **Tipografia:** fontes sem serifa para texto corrido (Inter, DM Sans), monospace para código (Fira Code, JetBrains Mono)
- **Densidade:** máximo 5 bullets por slide — se tiver mais, quebre em dois slides
- **Slide de missão:** use o layout de checklist do Gamma e destaque o entregável com uma cor diferente (verde)

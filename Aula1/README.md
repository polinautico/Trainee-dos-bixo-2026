# Aula 1 — Git e GitHub

## Por que você precisa disso?

Imagine que você e mais 4 pessoas estão desenvolvendo o sistema elétrico do barco. Cada um edita o mesmo arquivo de código. No final do dia, como vocês juntam tudo? Quem vai copiar e colar manualmente? E se dois editarem a mesma linha de forma diferente?

Sem controle de versão, o projeto vira um caos de arquivos `codigo_final.cpp`, `codigo_final_v2.cpp`, `codigo_final_ESSE_AQUI.cpp`.

**Git resolve isso.** Ele rastreia cada mudança, sabe quem fez o quê, quando, e permite que múltiplas pessoas trabalhem em paralelo sem destruir o trabalho umas das outras.

**GitHub** é onde o repositório fica hospedado na nuvem — é o "Google Drive" do código, mas muito mais poderoso.

---

## Conceitos fundamentais

> Quer entender a fundo a história do Git e como esses conceitos funcionam por baixo dos panos? Leia [historia-e-conceitos.md](./historia-e-conceitos.md) — tem diagramas e ilustrações explicando cada um.

| Conceito | O que é |
|----------|---------|
| **Repositório (repo)** | A pasta do projeto inteiro, com todo o histórico de mudanças |
| **Commit** | Um "salvo" com mensagem descrevendo o que mudou |
| **Branch** | Uma linha paralela de desenvolvimento — sua cópia para trabalhar sem afetar a principal |
| **Merge** | Juntar uma branch de volta à principal |
| **Pull Request (PR)** | Pedido formal para juntar sua branch, com revisão da equipe |
| **Clone** | Baixar o repositório remoto para sua máquina |
| **Push** | Enviar seus commits locais para o GitHub |
| **Pull** | Baixar as atualizações do GitHub para sua máquina |

---

## Parte 1 — Instalação e Configuração

> Guia completo de instalação para Windows, macOS e Linux (incluindo SSH): [instalacao.md](./instalacao.md)

### 1.1 Instalar o Git e criar conta no GitHub

Siga o guia de instalação acima. Volte aqui quando tiver o Git instalado e a conta criada.

Verifique a instalação abrindo o terminal (PowerShell ou Git Bash) e rodando:

```bash
git --version
```

Deve aparecer algo como `git version 2.x.x`.

### 1.2 Configurar sua identidade

Cada commit vai ter seu nome e email. Configure uma vez só:

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
```

Use o mesmo email da sua conta do GitHub.

---

## Parte 2 — Clonando o Repositório

Clonar = baixar o repositório para sua máquina.

```bash
git clone https://github.com/polinautico/Trainee-dos-bixo-2026.git
```

Isso cria uma pasta `Trainee-dos-bixo-2026` no diretório atual. Entre nela:

```bash
cd Trainee-dos-bixo-2026
```

Agora você tem uma cópia local conectada ao repositório remoto no GitHub.

---

## Parte 3 — O Fluxo de Trabalho

Nunca trabalhe direto na branch `main`. A `main` é a versão estável — mexer nela diretamente causa conflitos e pode quebrar o trabalho de todos.

O fluxo correto:

```
main ──────────────────────────────────────────► main (estável)
         │                              │
         └── seu-nome ─── commits ──── PR ──┘
```

### 3.1 Ver em qual branch você está

```bash
git branch
```

O `*` indica a branch atual. Você deve estar na `main`.

### 3.2 Criar sua branch

```bash
git checkout -b seu-nome
```

Substitua `seu-nome` pelo seu nome real, em letras minúsculas e sem espaços. Exemplo: `git checkout -b joao-silva`.

Confirme que mudou de branch:

```bash
git branch
```

### 3.3 Criar seus arquivos

Dentro da pasta `Aula1/`, crie uma pasta com seu nome e coloque seus arquivos lá. Exemplo de estrutura:

```
Aula1/
└── joao-silva/
    └── apresentacao.md
```

Copie o arquivo `Aula1/template-apresentacao.md` para `Aula1/seu-nome/apresentacao.md` e preencha com suas informações.

### 3.4 Ver o que mudou

```bash
git status
```

Mostra quais arquivos foram criados ou modificados. Arquivos em vermelho ainda não estão sendo rastreados.

### 3.5 Adicionar ao staging

O staging é uma área de preparação — você escolhe o que vai entrar no próximo commit.

Para adicionar um arquivo específico:

```bash
git add Aula1/seu-nome/apresentacao.md
```

Para adicionar tudo de uma vez (use com cuidado):

```bash
git add .
```

Rode `git status` novamente — os arquivos agora aparecem em verde.

### 3.6 Fazer o commit

```bash
git commit -m "[Aula 1] Apresentação - Seu Nome"
```

A mensagem do commit deve ser descritiva. Padrão da equipe: `[Aula X] Descrição - Nome`.

> Commits são permanentes no histórico. Escreva mensagens que façam sentido quando você ler daqui a 6 meses.

### 3.7 Enviar para o GitHub

```bash
git push origin seu-nome
```

Na primeira vez, o Git pode pedir autenticação com o GitHub.

---

## Parte 4 — Abrindo o Pull Request

1. Vá ao repositório no GitHub: `https://github.com/polinautico/Trainee-dos-bixo-2026`
2. Você verá um banner amarelo dizendo que sua branch foi enviada recentemente — clique em **"Compare & pull request"**
3. Preencha:
   - **Título:** `[Aula 1] Apresentação - Seu Nome`
   - **Descrição:** Escreva 2-3 linhas sobre você
4. Clique em **"Create pull request"**

Um membro da equipe vai revisar e fazer o merge.

---

## Parte 5 — Mantendo sua branch atualizada

Enquanto você trabalha, outros membros fazem merges na `main`. Para trazer essas atualizações para sua branch:

```bash
git checkout main
git pull origin main
git checkout seu-nome
git merge main
```

Faça isso regularmente para evitar conflitos grandes.

---

## Comandos de Referência Rápida

```bash
git status                        # ver estado atual
git branch                        # listar branches
git checkout -b nome-da-branch    # criar e entrar em nova branch
git checkout nome-da-branch       # mudar para branch existente
git add arquivo                   # adicionar ao staging
git add .                         # adicionar tudo ao staging
git commit -m "mensagem"          # criar commit
git push origin nome-da-branch    # enviar para o GitHub
git pull origin main              # baixar atualizações da main
git log --oneline                 # ver histórico de commits resumido
git diff                          # ver o que mudou desde o último commit
```

---

## Boas Práticas da Equipe

- **Uma feature por branch** — não misture coisas diferentes no mesmo PR
- **Commits pequenos e frequentes** — melhor que um commit gigante no final
- **Mensagens de commit descritivas** — "fix bug" é inútil; "corrige leitura incorreta do sensor de tensão quando bateria abaixo de 10V" é útil
- **Nunca force push na main** — se precisar, converse com a equipe antes
- **Revise PRs dos colegas** — code review é onde mais se aprende
- **Sua pasta, sua responsabilidade** — trabalhe dentro de `seu-nome/` para não pisar no trabalho dos outros

---

## Missão da Aula 1

1. Instalar Git e configurar com seu nome e email
2. Clonar o repositório `Trainee-dos-bixo-2026`
3. Criar branch com seu nome: `git checkout -b seu-nome`
4. Criar a pasta `Aula1/seu-nome/` e copiar o template para dentro: `Aula1/seu-nome/apresentacao.md`
5. Preencher o template com suas informações
6. Adicionar ao staging: `git add Aula1/seu-nome/apresentacao.md`
7. Fazer commit: `git commit -m "[Aula 1] Apresentação - Seu Nome"`
8. Push: `git push origin seu-nome`
9. Abrir PR no GitHub com título `[Aula 1] Apresentação - Seu Nome`

**Entregável:** PR aberto no GitHub, aguardando review.

# História do Git e Conceitos Fundamentais

---

## A vida antes do Git

Antes de sistemas de controle de versão, colaborar em código era um pesadelo. As opções eram:

- Compartilhar arquivos por email ou pen drive
- Ter um servidor central onde todos editavam os mesmos arquivos (torcia pra não colidir)
- Nomear arquivos manualmente: `projeto_v1.c`, `projeto_final.c`, `projeto_FINAL_de_verdade.c`

Os primeiros sistemas de controle de versão (CVS, SVN) resolveram parte disso com um modelo **centralizado**: um servidor único guardava o histórico, e todos os devs se conectavam a ele. Funcionava, mas tinha um problema grave — se o servidor caísse ou corrompesse, todo o histórico ia junto.

---

## O drama do Linux e o nascimento do Git

O kernel Linux é um dos maiores projetos de software colaborativo da história. Em 2002, a comunidade adotou o **BitKeeper** — um sistema de controle de versão proprietário — para gerenciar o código.

Em 2005, a relação entre a comunidade Linux e a empresa do BitKeeper azedou. A licença gratuita foi revogada.

Linus Torvalds, criador do Linux, ficou sem ferramenta e decidiu criar a própria. Seus requisitos eram claros:

- **Velocidade** — operações locais, sem depender de rede
- **Design simples**
- **Suporte forte a desenvolvimento não-linear** (milhares de branches em paralelo)
- **Distribuído** — cada desenvolvedor tem o histórico completo
- **Capaz de escalar** para projetos do tamanho do kernel Linux

Em **7 dias**, Torvalds tinha um protótipo funcional. Em **2 semanas**, o Git já gerenciava o próprio código do kernel Linux.

> *"I'm an egotistical bastard, and I name all my projects after myself. First 'Linux', now 'Git'."*
> — Linus Torvalds

"Git" é gíria britânica para "pessoa idiota/desagradável". Torvalds escolheu o nome de propósito.

---

## Distribuído vs. Centralizado

A maior diferença do Git para SVN e CVS:

**Centralizado (SVN):**
```
Dev A ──┐
Dev B ──┼──► Servidor central (histórico único)
Dev C ──┘
```
Se o servidor cair → ninguém trabalha.

**Distribuído (Git):**
```
Dev A (histórico completo)
Dev B (histórico completo)  ◄──► GitHub (espelho remoto)
Dev C (histórico completo)
```
Cada desenvolvedor tem uma cópia completa do repositório. O GitHub é apenas um espelho conveniente, não o único ponto de verdade.

---

## Os Três Estados

Esse é o conceito mais importante do Git. Todo arquivo no seu repositório vive em um de três estados:

![Três estados do Git](https://git-scm.com/book/en/v2/images/areas.png)

| Estado | Onde fica | O que significa |
|--------|-----------|-----------------|
| **Working Directory** | Sua máquina, pasta do projeto | Arquivo modificado mas não rastreado ainda |
| **Staging Area (Index)** | Memória do Git | Arquivo marcado para entrar no próximo commit |
| **Repository** | Banco de dados do Git (pasta `.git`) | Commit salvo permanentemente no histórico |

O fluxo é sempre:

```
editar arquivo → git add → git commit
(working dir)   (staging)  (repository)
```

`git add` não salva nada permanentemente — ele apenas diz ao Git "quero que essa mudança vá no próximo commit". Isso permite que você faça várias edições e escolha exatamente o que entra em cada commit.

---

## Commits são Snapshots, não Diffs

A maioria dos sistemas antigos (SVN, CVS) guarda apenas **diferenças** entre versões:

```
Versão 1: arquivo original
Versão 2: +linha 5, -linha 12
Versão 3: +linha 3
```
Para reconstruir a versão 3, precisam aplicar todos os diffs em sequência.

O Git pensa diferente. Cada commit é um **snapshot** — uma foto completa de todos os arquivos naquele momento:

![Snapshots no Git](https://git-scm.com/book/en/v2/images/snapshots.png)

Se um arquivo não mudou, o Git não armazena de novo — apenas guarda um ponteiro para a versão anterior. Isso torna o Git extremamente rápido para navegar no histórico.

Cada commit tem:
- Um identificador único (**hash SHA-1**), ex: `a3f5c2d`
- Referência ao commit anterior (pai)
- Autor, data e mensagem
- Snapshot de todos os arquivos

---

## Branches são Ponteiros Leves

No SVN, criar uma branch copiava todos os arquivos — caro e lento.

No Git, uma branch é simplesmente um **ponteiro** para um commit. Criar uma branch é criar um arquivo de texto com 40 caracteres. É instantâneo e ocupa quase zero espaço.

![Branch como ponteiro](https://git-scm.com/book/en/v2/images/branch-and-history.png)

Nessa imagem, `master` (equivalente à `main`) é apenas um ponteiro apontando para o commit mais recente da linha.

### HEAD — onde você está agora

`HEAD` é um ponteiro especial que indica **qual branch você está usando no momento**:

![HEAD apontando para branch](https://git-scm.com/book/en/v2/images/head-to-master.png)

Quando você roda `git checkout -b minha-branch`, o Git:
1. Cria um novo ponteiro `minha-branch` no commit atual
2. Move o `HEAD` para apontar para `minha-branch`

A partir daí, novos commits avançam `minha-branch` e a `main` fica onde estava.

![HEAD após criar nova branch](https://git-scm.com/book/en/v2/images/head-to-testing.png)

---

## Merge — juntando branches

Quando seu trabalho está pronto, você junta a branch de volta à `main`. O Git analisa o histórico e cria um **commit de merge** que une as duas linhas:

![Merge de branches](https://git-scm.com/book/en/v2/images/basic-merging-2.png)

O commit de merge tem **dois pais** — ele conhece a história das duas branches.

### E os conflitos?

Conflito acontece quando duas pessoas editam **a mesma linha** do mesmo arquivo em branches diferentes. O Git não sabe qual versão é a correta — ele para e pede para você decidir. O arquivo fica assim:

```
<<<<<<< HEAD (sua branch)
tensao = analogRead(A0) * 5.0 / 1023.0;
=======
tensao = analogRead(A0) * 3.3 / 1023.0;
>>>>>>> main
```

Você edita manualmente, escolhe qual versão manter (ou combina as duas), e finaliza o merge. Conflitos são normais em trabalho colaborativo — não entre em pânico.

---

## Remote — o repositório no GitHub

Seu repositório local e o repositório no GitHub são **cópias independentes**. Eles se sincronizam apenas quando você pede.

```
Repositório local          Repositório remoto (GitHub)
┌─────────────────┐        ┌─────────────────────────┐
│  working dir    │        │                         │
│  staging area   │        │    origin/main          │
│  .git/          │◄──────►│    origin/seu-nome      │
│    commits      │  push  │    origin/outra-branch  │
│    branches     │  pull  │                         │
└─────────────────┘        └─────────────────────────┘
```

`origin` é apenas o apelido padrão para o repositório remoto. Quando você roda `git push origin seu-nome`, está dizendo: "envie os commits da minha branch `seu-nome` para o remote chamado `origin`".

---

## Por que o Git ganhou?

Hoje o Git tem mais de **94% do mercado** de controle de versão. As razões:

- **Velocidade:** quase tudo é operação local — sem latência de rede
- **Integridade:** cada commit tem hash criptográfico, impossível corromper sem detectar
- **Branching barato:** criar branches é instantâneo, incentivando experimentação
- **Distribuído:** sem ponto único de falha
- **Ecossistema:** GitHub, GitLab, Bitbucket, GitHub Actions, CI/CD — tudo construído em cima do Git

O kernel Linux hoje tem mais de **30 anos de histórico** gerenciado inteiramente pelo Git — mais de 1 milhão de commits, contribuições de mais de 20.000 desenvolvedores ao redor do mundo.

---

## Referência

Todos os diagramas deste documento são do livro **Pro Git**, disponível gratuitamente em https://git-scm.com/book/en/v2 — a referência definitiva para aprender Git a fundo.

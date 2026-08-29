# obra

Uma **crew de agentes de IA** trabalhando no seu código, cada um no seu painel de terminal,
com um quadro de tarefas que você acompanha ao vivo.

```
┌─ BOSS ─────────────┬─ ENGENHEIRO ───────┬─ QA ───────────────┐
│ QUADRO DA OBRA     │ Implementa a tarefa│ Tenta QUEBRAR o    │
│ 9 concluídas       │ numa cópia isolada │ que foi feito      │
│ 3 em andamento     │ do repositório     │                    │
│                    ├────────────────────┼────────────────────┤
│ T-10 Fechar furos… │ REVISOR            │ PR                 │
│ T-11 Onboarding…   │ Procura defeito.   │ Fecha a entrega    │
│ T-12 Documentos…   │ Aprova ou REPROVA. │ em Pull Request.   │
└────────────────────┴────────────────────┴────────────────────┘
```

## A ideia

Um agente sozinho escreve código que compila e não funciona. A obra resolve isso com
**quatro olhares independentes** sobre a mesma tarefa:

| Papel | O que faz |
|---|---|
| **Engenheiro** | Implementa, numa cópia isolada do repositório (git worktree) |
| **QA** | Tenta **quebrar** o que o engenheiro fez — banco isolado, requisições simultâneas, entrada absurda |
| **Revisor** | Procura defeito e **pode reprovar**. É o único papel cuja função é dizer não |
| **PR** | Fecha a entrega aprovada em Pull Request |

O valor não está em escrever o código mais rápido — está em **alguém com a função de reprovar**.
Numa entrega real, o QA achou 7 defeitos e o revisor reprovou a primeira versão com o argumento
certo: *"o produto desta entrega é um número, e ele sai errado em duas frentes"*. Nada disso
apareceria em revisão por leitura.

## Como funciona

Cada agente vive num **painel do [herdr](https://github.com/herdr-dev/herdr)** e trabalha numa
**cópia isolada do repositório** (`git worktree`), então dois agentes nunca pisam no arquivo um do
outro. O boss escala a tarefa para o projeto certo lendo o **vocabulário** dela — "CT-e" vai para
o sistema fiscal, "frete" vai para o marketplace.

## Requisitos

- **Node.js 20+**
- **[herdr](https://github.com/herdr-dev/herdr)** — é ele que cria e comanda os painéis
- **[Claude Code](https://claude.com/claude-code)** — é o agente que roda dentro de cada painel
- **git** com suporte a worktree (qualquer versão moderna)

## Instalação

```bash
git clone https://github.com/gilvanecesar/obra.git
cd obra
cp obra.projetos.exemplo.json obra.projetos.json
$EDITOR obra.projetos.json     # descreva os SEUS repositórios
```

Cada projeto precisa de `slug`, `nome`, `dir` (absoluto, ou relativo à pasta-mãe dos
repositórios) e `palavras` — o vocabulário que faz o boss saber para onde escalar.

## Uso

```bash
# abre a sala: um tab do herdr dividido em 5 painéis
node scripts/obra-sala.mjs

# despacha uma tarefa para a crew
node scripts/obra.mjs abrir eng-1 "corrigir o cálculo do frete de retorno"

# o que cada agente está fazendo agora
node scripts/obra.mjs estado

# ler o que um agente produziu / falar com ele
node scripts/obra.mjs ler   eng-1
node scripts/obra.mjs falar eng-1 "refaça usando a função que já existe"

# encerrar (remove a cópia e o painel)
node scripts/obra.mjs fechar eng-1
```

E, se preferir o navegador ao terminal:

```bash
node scripts/obra-cockpit.mjs   # http://localhost:4477
```

## Os scripts

| Arquivo | Papel |
|---|---|
| `obra.mjs` | O boss — distribui trabalho para os agentes |
| `obra-sala.mjs` | Cria o tab "OBRA" com os 5 painéis |
| `obra-fluxo.mjs` | O maestro — aciona os agentes na sequência |
| `obra-quadro.mjs` | O quadro de tarefas, rodando contínuo no painel do boss |
| `obra-agente.mjs` | A TUI de status de cada painel |
| `obra-tarefas.mjs` | Armazém de tarefas (o que o herdr não sabe) |
| `obra-projetos.mjs` | Registro de quais repositórios a obra alcança |
| `obra-stream.mjs` | Leitura do log `stream-json` do Claude Code |
| `obra-painel.mjs` | Visão de cima, no navegador |
| `obra-cockpit.mjs` | O cockpit — janela única, no navegador |

## Avisos honestos

⚠️ **Worktree isola o GIT, não a máquina.** Um agente rodando com permissões amplas alcança
qualquer arquivo do seu computador — inclusive o repositório principal e os seus `.env`.
Saiba disso antes de soltar a crew num projeto que mexe com dinheiro.

⚠️ **Isto não é um produto.** É a ferramenta que eu uso no meu dia, publicada porque pode servir
a outra pessoa. Não há suporte, roadmap nem garantia.

⚠️ **Custa tokens.** Quatro agentes numa tarefa gastam várias vezes o que um gasta. Vale em
mudança que mexe com dinheiro, acesso, dado pessoal ou número que vira argumento de venda —
no dia a dia costuma sair mais barato fazer direto.

## Licença

MIT

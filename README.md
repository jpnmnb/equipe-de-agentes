# Agent Team

**English** | [Português](#português)

<p align="center"><img src="infographic.jpg" alt="Infographic with the six steps: your request, plan, agents in parallel, checking, independent reviewer and one single result" width="600"></p>

A skill that teaches Claude Code to work as a team. When a task is large, it splits the work among several agents, checks what each one delivered and brings everything together in a single answer. It answers in the language you write in. (*Equipe de agentes* is Portuguese for "agent team".)

## What it solves

In a long task, a single agent has to research, write and review its own work. It takes longer, may forget parts of the request and tends not to notice its own mistakes.

With this skill, each agent takes care of one part, and whoever reviews at the end took no part in producing it. You make the request once, without having to explain how to divide the work.

## What it does

1. **Assesses the size of the task.** Simple requests are done without a team, so as not to waste your usage limit.
2. **Understands the request.** If something important is missing, it asks up to 3 questions at once.
3. **Builds a plan.** It separates the parts, defines what depends on what and shows you a summary.
4. **Distributes the work.** It uses 2 to 4 agents per round, each with a role, such as researcher, writer or file organizer.
5. **Checks each delivery.** It opens the file, consults the source or runs the test. Whatever is wrong goes back to be fixed.
6. **Calls an independent reviewer.** It looks for errors, contradictions and requests left unanswered.
7. **Delivers one single result.** It also says what was not done or needs your decision.

## Flowchart

![Agent team flowchart](flowchart.png)

See also the [step-by-step explanation](flowchart.md).

## Usage examples

| Area | Request |
|---|---|
| Teaching | "Create a sequence of 8 lessons on functions, with activities and an assessment." |
| Blog | "Research this topic in several sources, write the post and check the data." |
| Research | "Compare what these 12 articles say about the same subject." |
| Files | "Read every document in this folder and build an index with summaries." |
| Programming | "Review this project for security, performance and organization." |

## When not to use it

It does not help with quick questions, short fixes or one-step tasks. Several agents use far more of your usage limit than one does, so the skill prefers to work alone when in doubt.

## What it does not do without you

The skill instructs Claude to wait for your approval before deleting, sending, publishing or buying anything, and before changing settings. The agents are also instructed not to make up data, quotes or sources. Even so, check the result before using it for something important.

## How to install

Copy the [`SKILL.md`](SKILL.md) file into a folder named `equipe-de-agentes` inside the Claude Code skills folder:

- Windows: `%USERPROFILE%\.claude\skills\equipe-de-agentes\SKILL.md`
- Mac and Linux: `~/.claude/skills/equipe-de-agentes/SKILL.md`

## How to use

For large tasks, Claude can activate the skill by itself. To call it directly, type the command and describe the task:

```text
/equipe-de-agentes Create a sequence of 8 lessons on functions, with activities and an assessment.
```

## Credits

The method of planning by dependencies and executing in rounds was inspired by the [swarms](https://github.com/am-will/swarms) project, by am-will. The text of this skill is original.

---

# Português

[English](#agent-team) | **Português**

<p align="center"><img src="infografico.jpg" alt="Infográfico com as seis etapas: seu pedido, plano, agentes em paralelo, conferência, revisor independente e resultado único" width="600"></p>

Uma skill que ensina o Claude Code a trabalhar em equipe. Quando a tarefa é grande, ele divide o trabalho entre vários agentes, confere o que cada um entregou e junta tudo em uma resposta só. Ela responde no idioma em que você escreve.

## O que ela resolve

Em uma tarefa longa, um agente sozinho precisa pesquisar, escrever e revisar o próprio trabalho. Ele demora mais, pode esquecer partes do pedido e tende a não notar os próprios erros.

Com esta skill, cada agente cuida de uma parte, e quem revisa no final não participou da produção. Você faz o pedido uma vez, sem precisar explicar como dividir o trabalho.

## O que ela faz

1. **Avalia o tamanho da tarefa.** Pedidos simples são feitos sem equipe, para não gastar seu limite de uso à toa.
2. **Entende o pedido.** Se faltar algo importante, faz até 3 perguntas de uma vez.
3. **Monta um plano.** Separa as partes, define o que depende do quê e mostra um resumo para você.
4. **Distribui o trabalho.** Usa de 2 a 4 agentes por rodada, cada um com um papel, como pesquisador, redator ou organizador de arquivos.
5. **Confere cada entrega.** Abre o arquivo, consulta a fonte ou roda o teste. O que estiver errado volta para correção.
6. **Chama um revisor independente.** Ele procura erros, contradições e pedidos que ficaram sem resposta.
7. **Entrega um resultado só.** Também avisa o que não foi feito ou precisa da sua decisão.

## Fluxograma

![Fluxograma da equipe de agentes](fluxograma.png)

Veja também a [explicação passo a passo](fluxograma.md).

## Exemplos de uso

| Área | Pedido |
|---|---|
| Aulas | "Monte uma sequência de 8 aulas de funções, com atividades e avaliação." |
| Blog | "Pesquise o tema em várias fontes, escreva o post e confira os dados." |
| Pesquisa | "Compare o que estes 12 artigos dizem sobre o mesmo assunto." |
| Arquivos | "Leia todos os documentos desta pasta e monte um índice com resumo." |
| Programação | "Revise este projeto olhando segurança, desempenho e organização." |

## Quando não usar

Ela não ajuda em perguntas rápidas, correções curtas ou tarefas de um passo só. Vários agentes gastam bem mais do limite de uso do que um só, por isso a skill prefere trabalhar sozinha quando há dúvida.

## O que ela não faz sem você

A skill orienta o Claude a esperar a sua aprovação antes de apagar, enviar, publicar ou comprar algo, e antes de mudar configurações. Os agentes também são instruídos a não inventar dados, citações ou fontes. Mesmo assim, confira o resultado antes de usar em algo importante.

## Como instalar

Copie o arquivo [`SKILL.md`](SKILL.md) para uma pasta chamada `equipe-de-agentes` dentro da pasta de skills do Claude Code:

- Windows: `%USERPROFILE%\.claude\skills\equipe-de-agentes\SKILL.md`
- Mac e Linux: `~/.claude/skills/equipe-de-agentes/SKILL.md`

## Como usar

Em tarefas grandes, o Claude pode ativar a skill sozinho. Para chamar direto, digite o comando e descreva a tarefa:

```text
/equipe-de-agentes Monte uma sequência de 8 aulas de funções, com atividades e avaliação.
```

## Créditos

O método de planejar por dependências e executar em rodadas foi inspirado no projeto [swarms](https://github.com/am-will/swarms), de am-will. O texto desta skill é próprio.

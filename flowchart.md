# How the agent team works

**English** | [Português](fluxograma.md)

![Agent team flowchart](flowchart.png)

## Step by step

1. **You make a request.** Claude becomes the team's coordinator.
2. **It assesses the size of the task.** If it is simple, it does it alone. The team comes in only when there are three or more independent parts, many sources or many files.
3. **It understands the request.** If something important is missing, it asks up to 3 questions at once.
4. **It builds the plan.** It separates the parts and defines what depends on what.
5. **It asks for your approval when needed.** This applies before any step that deletes, sends, publishes or buys something, or that changes settings.
6. **It puts the agents to work.** There are 2 to 4 per round, at the same time.
7. **It checks each delivery.** Whatever is wrong goes back to the agent. After two attempts, the coordinator solves it or tells you about the problem.
8. **It repeats the rounds** until every part is finished.
9. **It calls an independent reviewer,** who took no part in the production. The coordinator confirms the problems found and fixes them.
10. **It delivers one single result,** in your language, saying what is still pending.

## Flowchart as text (Mermaid)

GitHub and Obsidian turn the code below into a drawing.

```mermaid
flowchart TD
    A(["You make a request"]) --> B{"Is the task big?"}
    B -- "No" --> C["Works alone"]
    B -- "Yes" --> D["Understands the request<br/>up to 3 questions if something is missing"]
    D --> E["Builds the plan<br/>parts and what depends on what"]
    E --> F{"Will it delete, send, publish,<br/>buy or change settings?"}
    F -- "Yes" --> G["Waits for your approval"]
    G --> H
    F -- "No" --> H
    subgraph H["Round: 2 to 4 agents at the same time"]
        H1["Agent 1"]
        H2["Agent 2"]
        H3["Agent 3"]
    end
    H --> I["Coordinator checks each delivery"]
    I --> J{"Is it right?"}
    J -- "No, up to 2 attempts" --> H
    J -- "Yes" --> K{"Any part missing?"}
    K -- "Yes, next round" --> H
    K -- "No" --> L["Independent reviewer<br/>looks for errors and gaps"]
    L --> M["Coordinator confirms and fixes"]
    M --> N(["One single result, in your language"])
    C --> N
```

# Como funciona a equipe de agentes

[English](flowchart.md) | **Português**

![Fluxograma da equipe de agentes](fluxograma.png)

## Passo a passo

1. **Você faz um pedido.** O Claude vira o coordenador da equipe.
2. **Ele avalia o tamanho da tarefa.** Se for simples, faz sozinho. A equipe só entra quando há três ou mais partes independentes, muitas fontes ou muitos arquivos.
3. **Entende o pedido.** Se faltar algo importante, faz até 3 perguntas de uma vez.
4. **Monta o plano.** Separa as partes e define o que depende do quê.
5. **Pede sua aprovação quando é preciso.** Isso vale antes de qualquer etapa que apague, envie, publique ou compre algo, ou que mude configurações.
6. **Coloca os agentes para trabalhar.** São de 2 a 4 por rodada, ao mesmo tempo.
7. **Confere cada entrega.** O que estiver errado volta para o agente. Depois de duas tentativas, o coordenador resolve ou conta o problema a você.
8. **Repete as rodadas** até terminar todas as partes.
9. **Chama um revisor independente,** que não participou da produção. O coordenador confirma os problemas apontados e corrige.
10. **Entrega um resultado só,** no seu idioma, avisando o que ficou pendente.

## Fluxograma em texto (Mermaid)

O GitHub e o Obsidian transformam o código abaixo em desenho.

```mermaid
flowchart TD
    A(["Você faz um pedido"]) --> B{"A tarefa é grande?"}
    B -- "Não" --> C["Faz sozinho"]
    B -- "Sim" --> D["Entende o pedido<br/>até 3 perguntas, se faltar algo"]
    D --> E["Monta o plano<br/>partes e o que depende do quê"]
    E --> F{"Vai apagar, enviar, publicar,<br/>comprar ou mudar configurações?"}
    F -- "Sim" --> G["Espera a sua aprovação"]
    G --> H
    F -- "Não" --> H
    subgraph H["Rodada: 2 a 4 agentes ao mesmo tempo"]
        H1["Agente 1"]
        H2["Agente 2"]
        H3["Agente 3"]
    end
    H --> I["Coordenador confere cada entrega"]
    I --> J{"Está certo?"}
    J -- "Não, até 2 tentativas" --> H
    J -- "Sim" --> K{"Falta alguma parte?"}
    K -- "Sim, próxima rodada" --> H
    K -- "Não" --> L["Revisor independente<br/>procura erros e falhas"]
    L --> M["Coordenador confirma e corrige"]
    M --> N(["Resultado único, no seu idioma"])
    C --> N
```

# Workflows

In this module we will be implementing some basic workflows.

## Exercise 1 | CV outline generator

Create a simple prompt chaining workflow, consisting of at most three tasks that generates a CV outline (EN) based on a
job description.

<details>
<summary>💡 Hint</summary>

The idea of prompt chaining is decomposing the problem into separate steps/tasks, where each task is the input to the
next LLM call. What we _could_ do is:

1. summarize (get rid of the 'fluff' in text)
2. generate a draft
3. (gate ?)
4. generate CV outline

</details>

<details>
<summary>🔎 Sequence diagram</summary>

<center>

```mermaid
flowchart TD
    A(Job Description Input) --> B[LLM 1: Summarizer]
    B --> C(Requirements List)
    C --> D[LLM 2: Draft Builder]
    D --> E(Profile Summary Draft)
    E --> F[LLM 3: Outline Generator]
    F --> G(Final CV Outline)

    classDef inputNode fill:#458588,stroke:#076678,stroke-width:3px,color:#ebdbb2
    classDef llmNode fill:#689d6a,stroke:#427b58,stroke-width:3px,color:#fbf1c7
    classDef intermediateNode fill:#665c54,stroke:#504945,stroke-width:2px,color:#bdae93
    classDef finalNode fill:#d79921,stroke:#b57614,stroke-width:3px,color:#3c3836

    class A inputNode
    class B,D,F llmNode
    class C,E intermediateNode
    class G finalNode
```

</center>

</details>

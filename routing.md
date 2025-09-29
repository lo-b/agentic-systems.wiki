# 04 Worfklows | Specialized CV outline generation

## Simple route workflow

Create an LLM routing system which automatically classifies input and routes it to specialized processing functions
based on content analysis.

<details>
<summary>💡 Hint</summary>

The idea of _routing_ is to have an LLM label the input first. Using the label, the task if forwarded to the
corresponding node for processing. For a simple routing setup we have to:

1. Create a router node
2. Create separate nodes for each label
3. Route decision to appropriate node; generates CV outline

</details>

<details>
<summary>🔎 Simple routing diagram</summary>

<center>

```mermaid
flowchart TD
    A(Job Description Input) --> B[Router LLM]
    B --> D(LowCode LLM)
    B -.-> F(IntegrationDev LLM)
    B -.-> G(DataEngineer LLM)
    D --> H(RESPONSE)
    F -.-> H(RESPONSE)
    G -.-> H(RESPONSE)

    classDef inputNode fill:#458588,stroke:#076678,stroke-width:3px,color:#ebdbb2
    classDef llmNode fill:#689d6a,stroke:#427b58,stroke-width:3px,color:#fbf1c7
    classDef intermediateNode fill:#665c54,stroke:#504945,stroke-width:2px,color:#bdae93
    classDef finalNode fill:#d79921,stroke:#b57614,stroke-width:3px,color:#3c3836

    class A inputNode
    class B,D,F,G llmNode
    class C,E intermediateNode
    class H finalNode
```

</center>

</details>

## Promptchaining + route

Expand the routing workflow with prompt chaining. In particular, incorporate the following tasks/steps:

- sumamrization
- draft generation

<details>
<summary>💡 Hint</summary>

The steps will be new nodes in the (workflow) graph. Where would you place them, does it matter?

</details>

<details>
<summary>🔎 Chained routing diagram</summary>

<center>

```mermaid
flowchart TD
    A(Job Description Input) --> B[summarization]
    B --> C(Requirements List)
    C --> D[build draft]
    D --> E(Profile Summary Draft)
    E --> F[router]
    F --> G[low_code]
    F -.-> H[integration_dev]
    F -.-> I[data_engineer]
    G --> Z(RESPONSE)
    H -.-> Z(RESPONSE)
    I -.-> Z(RESPONSE)

    classDef inputNode fill:#458588,stroke:#076678,stroke-width:3px,color:#ebdbb2
    classDef llmNode fill:#689d6a,stroke:#427b58,stroke-width:3px,color:#fbf1c7
    classDef intermediateNode fill:#665c54,stroke:#504945,stroke-width:2px,color:#bdae93
    classDef finalNode fill:#d79921,stroke:#b57614,stroke-width:3px,color:#3c3836

    class A inputNode
    class B,D,E,F,G,H,I llmNode
    class C,E intermediateNode
    class Z finalNode
```

</center>

</details>

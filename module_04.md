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

```mermaidjs
graph LR
    subgraph "Simple CV generation using prompt chaining"
    A[Full Job Description JD text] --> |Input| B("1: LLM 1 - Summarizer")
    B --> |"Task: Extract top 5 mandatory skills and 3 main responsibilities"| C[Output: Concise, bulleted list of requirements]
    C --> |Input from Step 1| D("2: LLM 2 - Draft Builder")
    D --> |"Task: Convert requirements list into 3-5 draft narrative sentences"| E[Output: Short, keyword-rich paragraph draft for Profile Summary]
    E --> |Input from Step 2| F("3: LLM 3 - Outline Generator")
    F --> |"Task: Generate three-part CV outline, suggesting project categories"| G[Final Structured Outline]
    end

    %% Gruvbox Color Styling
    classDef inputNode fill:#458588,stroke:#076678,stroke-width:3px,color:#ebdbb2
    classDef llmNode fill:#b16286,stroke:#8f3f71,stroke-width:3px,color:#fbf1c7
    classDef outputNode fill:#689d6a,stroke:#427b58,stroke-width:3px,color:#fbf1c7
    classDef finalNode fill:#d79921,stroke:#b57614,stroke-width:3px,color:#3c3836

    class A inputNode
    class B,D,F llmNode
    class C,E outputNode
    class G finalNode
```

</details>

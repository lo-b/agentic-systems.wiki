# 01 LangChain Basics | Documents

A Document in LangChain stores a piece of text (`page_content`) and (optionally) associated `metadata` as a dictionary.

Documents can be created manually like so:

```python
from langchain_core.documents import Document

doc = Document(
    id="f0599789-840f-4aa4-8d43-4a45b30bc41c",      # unique identifier for a document
    page_content="Hello agentic world!",            # string text of the document
    metadata={                                      # dictionary of metadata
        "title": "greeting",
        "label": "foo",
        "tag": "bar",
    },
)
```

> You will probably work with documents _returned by some loader_. LangChain supports a lot of document loaders out of
> the box; see [Document loaders](https://docs.langchain.com/oss/python/integrations/document_loaders).

## Exercise 01 | Adding numbers using runnables

Load the `./resources/some_file.md` markdown file as a document.

Use a runnable that multiplies inputs from the A and B title headers and returns the result.

<details>
<summary>💡 Hint</summary>

1. Use the unstructured markdown loader; grab title categories with depth 1;

2. Remember that a runnable can only have a single (e.g. a dict) input

3. Metadata of a document will be a dict with varying keys,

</details>

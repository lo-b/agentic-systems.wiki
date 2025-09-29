# Exercise 1 | Local indexer

Create an local (in memory) retriever by indexing the 'The Little Go Book'.

> Indexing of the whole book might take a while (~1m on old hardware).

> It might be useful to save the store itself to disk (takes up <10MB; ~40 times larger than original book).

Ask the retriever questions like:

1.  "do a for loop"

2.  "iterate over array"

and evaluate it's performance.

<details>
<summary>💡 Code Hint</summary>

```python
from langchain_community.document_loaders import PyPDFLoader
from langchain_core.vectorstores import InMemoryVectorStore
from langchain_nomic import NomicEmbeddings

def index_book(path: str, tmp_path: str) -> InMemoryVectorStore:
    raise NotImplementedError("Replace me")
    # create embedding model

    # initialize store

    # (optional) logic to save

    # create PDF loader & load docs

    # optional print to check out data

    # add docs to the store and return store
```

</details>

<details>
<summary>💭 Improvement</summary>
By default indexing will happen per page, meaning results will also show full pages. Is there a way to make more
meaningful text pieces/chunks?
</details>

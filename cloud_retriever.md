## Exercise 2 | Cloud index

1. Using a Google Account, [sign up for a Qdrant account](https://cloud.qdrant.io/login)
2. Create a new Free Cluster
3. Copy/temporarily store the API key and the cluster its endpoint
4. Store the API key and endpoint URL in the `.env` file, e.g.:

```text
QDRANT_API_KEY=eyJ******30
QDRANT_CLUSTER_ENDPOINT=https://<guid>.europe-west3-0.gcp.cloud.qdrant.io
```

5. (write code)
6. After uploading, go to **_Clusters_** > _your cluster_ > **_Cluster UI_**
7. Select your **_Collection name_** > (**_Actions_**) > **_Visualize_**
8. Hit _RUN_ in the editor on the right side.

> **_Q_**: Which clusters/groups of points stand out?

<details>
<summary>💡 Code hint</summary>

```python
from os import environ
from statistics import median
from uuid import uuid4

from dotenv import load_dotenv
from langchain_community.document_loaders import PyPDFLoader
from langchain_core.documents import Document
from langchain_nomic import NomicEmbeddings
from langchain_qdrant import QdrantVectorStore
from langchain_text_splitters import RecursiveCharacterTextSplitter
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams

assert load_dotenv(), ".env file missing or empty"


def load_pdf_as_docs(
    path: str, chunk_size_overlap: tuple[int, int] | None = None
) -> list[Document]:
    # create pdf loader & load docs

    # (optional) chunk documents with size and overlap (tuple values)

    # return loaded docs


def vector_store_index(
    docs: list[Document],
    collection_name: str,
    batch_size: int = 128,
) -> QdrantVectorStore:
    # create embedding model

    # determine embedding length

    # create client

    # check if collection exsits, if not create it;

    # initialize vector store

    # add docs to store
    # (optional) simple check to see if we've already added docs

    # return vector store
```

</details>
<details>
<summary>💬 answer</summary>

(local `nomic-embed-text-v1.5` + no cleaning) points only containing the _page number_ are grouped together.

</details>

## Setup a vector store | Qdrant Cloud (SaaS)

> Qdrant is the most advanced vector database with highest RPS, minimal latency, fast indexing, high control with
> accuracy, and so much more -- [Qdrant vector database](https://qdrant.tech/qdrant-vector-database/)

1. [Sign up for a account](https://cloud.qdrant.io/)
2. Create a **_free_** new cluster:

![create-free-cluster](./assets/create-free-cluster.png)

3. Set the `QDRANT_API_KEY` environment variable to the generated API key:

> Optionally, store the API credential in a password manager

![api-created-key.png](./assets/api-created-key.png)

4. Set `QDRANT_CLUSTER_ENDPOINT` to your Qdrant Cloud cluster endpoint:

![qdrant-cluster-endpoint](./assets/qdrant-cluster-endpoint.png)

## Visualize collection

1. Go to **Clusters** (1) and select your cluster name (2):

![go-to-qdrant-cloud-cluster](./assets/go-to-qdrant-cloud-cluster.png)

2. Go to the **Cluster UI**:

![go-to-qdrant-cluster-ui](./assets/go-to-qdrant-cluster-ui.png)

3. Select a collection:
   > `module_02` contains and exercise to index the _The Little Go Book_ by Karl Seguin,, creating a collection of 'points'
   > (embeddings) of the 'entire' (94 pages) book.

![go-to-qdrant-collection](./assets/go-to-qdrant-collection.png)

4. Go to **_visualize_** tab:

![go-to-qdrant-visualize-collection](./assets/go-to-qdrant-visualize-collection.png)

5. **_Run_** the sample query to visualize 500 (all) points:

![run-qdrant-visualization-query](./assets/run-qdrant-visualization-query.png)

The UI might be a bit wonky/clunky but you should be able to **hover over** a point and see:

- `metadata` about a document when it was uploaded (either manually or automatically by a LangChain loader)
- `page_content` containing the actual information, chunk of data

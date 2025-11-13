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

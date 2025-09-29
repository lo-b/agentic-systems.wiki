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

> **_A_**: (local `nomic-embed-text-v1.5` + no cleaning) points only containing the _page number_ are grouped together.

</details>

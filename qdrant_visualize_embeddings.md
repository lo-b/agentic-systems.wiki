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

# Fixing common issues

## LangSmith error: failed to POST

```text
Failed to send compressed multipart ingest: langsmith.utils.LangSmithError: Failed to POST https://api.smith.langchain.com/runs/multipart in LangSmith API. HTTPError('403 Client Error: Forbidden for url: https://api.smith.langchain.com/runs/multipart', '{"error":"Forbidden"}\n') ?
```

It is probably the case that you chose a data region in EU West, ad
Add an additional env variable to `.env`:

## 'Exception in ASGI application'

```text
[error    ] Exception in ASGI application
[uvicorn.error] api_variant=local_dev langgraph_api_version=0.5.0 thread_name=MainThread
Traceback (most recent call last):
...
```

The `solutions` branch contains a LangGraph graph that uses MCP. On startup the MCP client will try to connect with
a (custom) GitHub MCP server, that is running.

If the (MCP) client is unable to connect, the above error will be thrown (repeatedly).

The UI will probably work without issues.

To make the errors go away, either:

- remove the line that load the module_05 agent in the [langgraph.json file](https://github.com/lo-b/agentic-systems/blob/solutions/langgraph.json)
- start the MCP server with the following command:
  ```shell
  uv run module_05/custom_github_server.py
  ```

## BlockingError

```text
BlockingError("Blocking call to socket.socket.send\n\nHeads up! LangGraph dev identified a synchronous blocking call in
your code. When running in an ASGI web server, blocking calls can degrade performance for everyone since they tie up
the event loop.\n\nHere are your options to fix this:\n\n1. Best approach: Convert any blocking code to use async/await
patterns\n   For example, use 'await aiohttp.get()' instead of 'requests.get()'\n\n2. Quick fix: Move blocking
operations to a separate thread\n   Example: 'await asyncio.to_thread(your_blocking_function)'\n\n3. Override (if you
can't change the code):\n   - For development: Run 'langgraph dev --allow-blocking'\n   - For deployment: Set
'BG_JOB_ISOLATED_LOOPS=true' environment variable\n\nThese blocking operations can prevent health checks and slow down
other runs in your deployment. Following these recommendations will help keep your LangGraph application running
smoothly!")
```

As the error states, using LangGraph to start an Agent Server in dev, and using synchronous/blocking (non-awaited)
calls will raise the error above. Either:

- as stated, run `uv run langgraph dev --allow-blocking` to allow blocking calls -- suppressing the error;
- use the `async` variant of a call, i.e. use `await graph.ainvoke()` instead of `graph.invoke()`.

## New workflow not showing up

For LangGraph to 'correctly' bind your workflow/graph and be able to use it (thru the UI), the config file
`langgraph.json` has to be set up correctly.

Furthermore:

- check the terminal/CLI for any errors;
- ensure the graph its name maps to the corresponding name exported in the `langgraph.json` file

> See the docs for further information: [Application Structure | Configuration file](https://docs.langchain.com/langsmith/application-structure#configuration-file)

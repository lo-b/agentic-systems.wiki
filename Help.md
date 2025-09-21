# Fixing common issues

## New workflow not showing up

For LangGraph to 'correctly' bind your workflow/graph and be able to use it (thru the UI), `__init__.py` and
`langgraph.json` have to be set up correctly.

The `__init__.py` file defines the public API of the `workflows` package. It should import your graphs _within the
`workflows` dir_ (e.g. `from prompt_chaining import prompt_chain`) and its `string` name should be added to the
`__all__` list.

Furthermore,

- check the terminal/CLI for any errors;
- ensure the graph its name maps to the corresponding name exported in the `langgraph.json` file

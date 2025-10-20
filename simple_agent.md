# 05 | Semi-autonomous agent

Create an agent that is able to perform GitHub Pull Request (PR) related tasks based on natural language.

Example conversation:

1. > 🧑: "Based on the changed files, generate an appropriate PR description \[for PR with ID 2, in repository
   > 'SimpleFaaS'\]"

2. > 🤖: Thinking... (determine what tools -- if any -- to call, e.g. `pull_request_get_files`, `update_pr_description`)
   - > 🔧: `pull_request_get_files`: retrieving _what changed_

   - > 🔧: `update_pr_description`: generate a description based on the changes

3. > 🤖: I've successfully updated the description. PR changes overview: ...

## Exercise 01 | Description generation

Create a chatbot that is able to update a pull request its description, based on files changed.

<details>
<summary>💡 Hint</summary>
<br>

_Binding tools to an LLM_ can be done in many ways. A rudimentary solution would be to hard-code the workflow itself
(a graph with a pre-determined nodes & edges). However, this would not be 'agentic' and results in a lot of
implementation using code.

Instead, to get a good out-of-the box agentic/autonomous experience, you could do the following:

1. Implement a ReAct agent (**using custom state**, useful to already add this for later exercises)
2. Create a (custom) MCP server exposing necessary GitHub actions and context.
   > I did not get the official GitHub MCP server working; created a custom MCP server, wrapping GitHub API calls.

</details>

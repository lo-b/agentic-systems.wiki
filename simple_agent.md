# 05 Simple semi-autonomous agent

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

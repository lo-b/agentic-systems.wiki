# 01 LangChain Basics | Documents

## Exercise 01 | Adding numbers using runnables

Load the './resources/some_file.md' markdown file as a document.

Use a runnable that multiplies inputs from the A and B title headers and returns the result.

<details>
<summary>💡 Hint</summary>

1. Use the unstructured markdown loader; grab title categories with depth 1;

2. Remember that a runnable can only have a single (e.g. a dict) input

3. Metadata of a document will be a dict with varying keys,

</details>

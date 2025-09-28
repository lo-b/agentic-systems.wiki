# 01 LangChain Basics | Chaining

## Exercise 01 | Sequential Adder

> Exercise might be a little counter-intuitive; main goal is _chaining itself_

Using the _previously created_ `adder` **_runnable_**, create a chain of two adders.

<details>
<summary>💡 Hint</summary>
<br>

What happens when you run one adder right after another adder? Which inputs get passed, and what is the output?

Could we solve this with an intermediate function?

</details>

<details>
<summary>Code</summary>
<br>

```python
t: RunnableLambda[int, dict[str, int]] = RunnableLambda(
    lambda x: {"a": x, "b": x}, name="transform"
)
```

</details>

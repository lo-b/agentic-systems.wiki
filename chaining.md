# 01 LangChain Basics | Chaining

## Exercise 01 | Sequential Adder

> Exercise might be a little counter-intuitive; main goal is _chaining itself_

Using the _previously created_ `adder` **_runnable_**, create a chain of two adders.

<details>
<summary>💡 Hint</summary>
<br>

Use `RunnableSequence` to execute **_runnables_** in sequence.

What happens when you run one adder right after another adder? (Which inputs get passed, and what is the output?)

How could we solve this?

<details>
<summary>Code</summary>
<br>

You can use this runnable `t` to transform a single digit input into a dictionary with two keys (`a` and `b`) containing a number.

```python
t: RunnableLambda[int, dict[str, int]] = RunnableLambda(
    lambda x: {"a": x, "b": x}, name="transform"
)
```

</details>

</details>

## Exercise 02 | Parallel Adder

Using the _previously created_ `adder` **_runnable_**, create a **parallel chain** of adders (two in- and outputs).

## Exercise 03 | Sequential Parallel

Create a _sequential chain_ with the following signature:

`f(a, b) -> c` (a function that takes two inputs `a`, `b` and returns an output `c`), and the following chain:

1. run the adder in parallel
2. run the adder, again, on the output of _step 1_.

<details>
<summary>💡 Hint</summary>
Build 'inside-out'; first build the parallel chain; then chain this again (as a sequence).

</details>

## Exercise 04 | Sequence with LCEL

Composition of runnables is also possible using LangChain Expression Language (LCEL).

Compose a chain that adds parenthesis '()' around its input **three times**.

## Exercise 05 | Parallel chain with LCEL

Create a parallel chain using LCEL.

Note that the bar operator (`|`) can only be used to create a `RunnableSequence` from two runnables.

A dictionary itself is not a runnable.

<details>
<summary>💡 Hint</summary>

Use `RunnablePassthrough`.

</details>

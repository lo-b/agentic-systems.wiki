# 01 Langchain Basics | Runnables

## Exercise 01 | Add One

Write a _function based runnable_ that, when invoked, adds one to the input and returns it.

<details>
<summary>💡 Hint</summary>
<br>

1. import the `RunnableLambda` class
2. create a new function that `returns` the (incremented) input
3. wrap the function (name) in a runnable lamda
4. `invoke` the runnable with some input
</details>

## Exercise 02 | Adder

Create a function based runnable that 'takes two arguments' and returns their sum.

Note, inputs to runnable functions need to be a **SINGLE** argument. In other words, the follow will not work:

```python
def _adder(a, b):
    # ...

broken_adder = RunnableLambda(_adder)
```

<details>
<summary>💡 Hint</summary>
<br>

A _dictionary as input_, would be singular; in the function itself we can 'unpack' the dictionary arguments.

</details>

## Exercise 03 | Greeter

Create a class based runnable that returns "Hello World!"

<details>
<summary>💡 Hint</summary>
<br>

A python class implementing the **call** function is considered a callable because the instance is able to be called as
if it were a function

```python
class MyClass:
      def __call__(self):
        print("hello")

a = MyClass()  # instantiate
a(3)  # call
```

The **init** method acts like a constructor, defining how an object is created: in this case we should pass a simple
greeting message and 'store it in the object itself' (self.greeting).

In the **call** method use the greeting message and concatenate it with the invoked input.

</details>

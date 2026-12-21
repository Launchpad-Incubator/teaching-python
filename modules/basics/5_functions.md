# Functions

## How functions function

Now, let's talk about _functions_. At its core, function is a reusable block of
code. We've already called two built-in Python functions, `print` and `input`.
Functions are defined with the `def` keyword in Python, and called with parentheses.
They can return values using the `return` keyword, and take arguments using the
parentheses when they're defined. Let's define our own.

```python
def add(a, b):
    return a + b
```

This function would be called with:

```python
sum = add(3, 4)
print(sum)
```

Which would print `7`.

This is a function, `add`, which returns the sum of the two numbers it adds together.
But functions don't just have to return values. They can run their own code, too.
Look at this example, where the function greets a person based on their name.

```python
def greet(name):
    print(f"Hello, {name}")
```

This example shows a function that doesn't return anything, and just runs its own
code. It also introduces _f-strings_. F-strings, also known as formatted strings,
are strings that interpolate, or insert, variables into the value.

## Function type hints

We can type hint functions, too. The arguments use the `:` operator, just like
variables. The return type can be denoted with `->`. For example:

```python
def multiply(a: float, b: float) -> float:
    return a * b
```

## In the calculator

The first function we'll write will get the two numbers for the operation. It'll
look something like this:

```python
def get_numbers() -> tuple[float, float]:
    first: float = input("Enter first number: ")
    second: float = input("Enter second number: ")
    return (first, second)
```

We can also extract the dashboard drawing to a function, like so:

```python
def dashboard() -> None:
    print("""### CALCULATOR ###
#                #
#  1. Add        #
#  2. Subtract   #
#  3. Multiply   #
#  4. Divide     #
#                #
##################""")
```

And call it with:

```python
dashboard()
```

We can also write a function that formats the answer. I'll challenge you to write
a function that, given the operation (1, 2, 3, or 4 corresponding to the ones on
the dashboard), the first and second numbers, and the result, will print out
something human-readable using `print` and f-strings. It can look like

```text
The answer to 3 + 3 is 6.
```

or

```text
3 + 3 = 6
```

or something else entirely.

## Conclusion

Functions are one of the key parts of writing good programs. They're one of the
most versatile elements of programming. We've learned how to define and call them.

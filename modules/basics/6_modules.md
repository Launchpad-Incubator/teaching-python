# Modules

## Using someone else's wheel

Nobody wants to reinvent the wheel. That's why Python's modules exist. They help
you use all sorts of functionality, without having to write it yourself. Let's
learn about how to use the builtin modules Python ships with.

### How to use a module

The `import` keyword imports a module into your program. Here's an example importing
the `math` module:

```python
import math

print(math.sqrt(4))
```

Which prints `2.0`. Now, if we only want to grab the square root functionality from
`math`, we can use `from` like this:

```python
from math import sqrt

print(sqrt(9))
```

Which prints `3.0`.

> [!TIP]
> See [this article](https://www.geeksforgeeks.org/python/built-in-modules-in-python/) for some common builtin modules.

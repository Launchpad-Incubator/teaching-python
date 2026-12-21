# Variables

## What's a variable?

A variable is simply a value that can be set and used. In Python, variables are
set using the `=` operator. They can be given values of many types, like strings,
numbers, and booleans (`True` or `False` values).

```python
my_string = "This is a string!"
my_number = 14
my_boolean = True
```

## Type hints

Variables can be given _type hints_ with the `:` operator, so that the IDE can
give you more help with the variable type.

```python
my_string: str = "Type hinted string"
my_integer: int = 98
my_float: float = 3.1415
my_boolean: bool = false
```

Type hints also go to more advanced types, like _lists_, _tuples_, and
_dictionaries_. Lists are lists of values that all share a type, like this:

> [!IMPORTANT]
> Lists are what's called _zero-indexed_. That means that index 0 of the list
> is the first item of the list.

```python
my_list: list[int] = [13, 15, 16]

print(my_list)
print(my_list[2])
```

```text
[13, 15, 16]
16
```

Tuples are just groupings of any type, like so:

```python
my_tuple: tuple[str, str, int] = ("Aidan", "McMillan", 14)
```

Dictionaries map one value to another. For example:

```python
my_dict: dict[str, int]: [
  "one": 1,
  "two": 2,
  "three": 3,
]
```

## For the calculator

In our `main.py` file, we can create a variable `command` of type `string` which
stores our user input. We can set it equal to `input()`, which gets an input
from the user. That looks like this (written after our other dashboard code):

```python
command = input("Select operation: ")
```

## Conclusion

We've just learnt variables, one of the most useful topics in programming, and
learned about types and the `input()` function.

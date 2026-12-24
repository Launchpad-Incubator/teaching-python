# Variables

## What's a variable?

A variable is simply a value that can be set and used. In Python, variables are
set using the `=` operator.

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
my_boolean: bool = False
```

Here we see the string from before, as well as an integer type (any number,
including negative, without a decimal), a float type (which can have a decimal),
and a boolean type (`True` or `False`).

Type hints also go to more advanced types, like _lists_, _tuples_, and
_dictionaries_.

## Compound Types

Now let's talk about _compound types_, types that build on the basic ones. The
main compound types are tuples, lists, and dictionaries.

> [!IMPORTANT]
> Tuples and lists are what's called _zero-indexed_. That means that index 0 is
> the first item, index 1 is the second, and so on. This can sometimes cause
> what are called "off-by-one errors" when programmers mess up by just one,
> usually because of this.

### Tuples

Tuples are groupings of values, useful for when functions need to return
multiple values, or for when data would make more sense in a group. Here's
an example:

```python
my_tuple: tuple[str, str, int] = ("Aidan", "McMillan", 14)
```

### Lists

Lists (also sometimes called arrays) are lists of values that all share a type.
They're useful for when there are multiple data points or inputs to be processed,
and are used like this:

```python
my_list: list[int] = [13, 15, 16]

print(my_list)
print(my_list[2])
```

```text
[13, 15, 16]
16
```

### Dictionaries

Dictionaries map one value to another. They can be compared to lists, the key
difference being that a list maps an index to a value, while a dictionary can
map anything. Dictionaries can be used in two distinct cases: (1) as maps and
(2) as option sets. Dictionaries can be used as a map from the key to the value,
such as `word_to_int` below. However, they can also be used as option sets, like
`search_params`. Here's an example of a dictionary as a map:

```python
word_to_int: dict[str, int] = {
    "one": 1,
    "two": 2,
    "three": 3,
}

print(word_to_int)
print(word_to_int["two"])
```

```text
{'one': 1, 'two': 2, 'three': 3}
2
```

This maps a `str` (the number in word form) to an `int` (the number as a digit).

Here's an example using a dictionary as an option set, representing a Pokemon:

```python
charizard: dict[str, str] = {
    "name": "Charizard",
    "evolves_from": "Charmander",
}
```

If we want to add the HP, we'll need to update the type hint using what's called
a _union type_. Union types allow us to allow either of two (or more) types. For
example, the type hint `str | int` allows us to provide a `str` or an `int`, allowing
us to add a `health` attribute, like this:

```python
charizard: dict[str, str | int] = {
    "name": "Charizard",
    "evolves_from": "Charmander",
    "health": 220,
}
```

In order to add attacks, we can also add compound types inside of each other and
use union types inside of those.

```python
charizard: dict[str, str | int | list[dict[str, str | int]]] = {
    "name": "Charizard",
    "evolves_from": "Charmander",
    "health": 220,
    "attacks": [
        {
            "name": "Incinerate",
            "damage": 90
        },
        {
            "name": "Heat Blast",
            "damage": 180
        }
    ],
}
```

Dictionaries can be hard to wrap your brain around. It might help to think about
an actual dictionary. When you open it (indexing), you look for a word (key) and
read the definition (value).

## For the calculator

In our `main.py` file, we can create a variable `command` of type `string` which
stores our user input. We can set it equal to `input()`, which gets an input
from the user with an optional prompt. That looks like this (written after
our dashboard code):

```python
command = input("Select operation: ")
```

## Conclusion

We've just learnt variables, one of the most useful topics in programming, and
learned about types and the `input()` function.

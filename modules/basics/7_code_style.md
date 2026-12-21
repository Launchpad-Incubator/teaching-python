# Code Style

## Comments

### What's a comment?

A comment is a line in Python starting with `#`. It allows you to write notes in
your code, without them actually getting run.

```python
# This is a comment
print("This will print")
# print("But this won't")
```

They let you write why you made a decision, or a small to-do for a line. They
also allow you to tell tools to ignore a line or section, and I'll use them
from now on to show expected output, like this:

```python
print(2 * 2)
# 4
```

### Why not?

Your code is the best description of what your code does. If you're using comments
to show what code does, then the code isn't clear enough. This is a code problem,
not a comment problem. For example, this isn't something that needs more comments:

```python
# This doesn't need more comments
if is_logged_in:
    if username == "johnsmith":
        if is_admin:
            if not is_banned:
                print("Welcome to admin panel")

# It needs to be better written
if (is_logged_in
    and is_admin
    and not is_banned
    and username == "johnsmith"
):
    print("Welcome to admin panel")
```

## Documentation (and docstrings)

> Well, if I can't use comments, how do I write documentation?

Well, _docstrings_ exist for that exact purpose. Using triple quotes (`"""`), you
can write documentation for modules and functions.

```python
def add(a: float, b: float) -> float:
    """
    Adds two numbers.

    Args:
        a (float): First number to add
        b (float): Second number to add

    Returns:
        (float): The sum
    """
    return a + b
```

> ![TIP]
> Many tools exist for generating docstrings, and they're very helpful. See
> if you can find one, it'll make your life a lot easier.

## Refactoring

Refactoring is the process of moving code around so it's more readable. The most
basic example of refactoring is extracting logic to a function. When one function
gets too complex, you can extract part of the logic to another function. We
demonstrated this in the functions unit, where we moved the dashboard printing
out to its own function.

> But when do I extract logic to its own function?

That's a good question. Generally, when logic gets used twice, it should be extracted.
However, I think that some pieces of code should be extracted even if they're only
used once. [This video](https://www.youtube.com/watch?v=CFRhGnuXG-4) by CodeAesthetic shows a great rule of thumb for refactoring.
If logic is on a different "layer" of the code, it should probably be extracted.

## Conclusion

That's the end of the basics. You're officially free to check out any of the
other modules or resources, in any order.

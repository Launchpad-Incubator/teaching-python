# Control Flow

## Controlling the flow

Programs wouldn't be as widely used as they are if they couldn't adapt to inputs.
Control flow statements do exactly that. Using `if`, `elif`, `else`, `for`, `try`,
`catch`, `finally`, `match`, `case`, and `while`, we can make our programs react
to our inputs.

### Comparisons

There are many different comparisons you can do in Python. The main ones are `>`,
`<`, `<=`, `>=`, `==`, and `!=`. You can compare numbers and variables.

> [!IMPORTANT]
> Make sure you use `==` instead of `=`. The single equals sign is called the
> "assignment operator", and it will error if you try to use it in an `if`
> statement.

```python
if 2 == 2:
    print("Two equals two")

x = 4

if x == 5:
    print("This one won't print")
elif x > 2:
    print("But this one will")
```

The different statements work as follows:

### If/elif/else

These statements make your program do something **if** the condition evaluates to
`True`. Here's an example:

```python
if 2 > 3:
    print("This won't run")
elif 6 <= 4:
    print("This also won't run")
else:
    print("But this will!")
```

Let's dissect that. First, we check if 2 is greater than 3. That's `False`, so
we move on to the `elif` statement, short for `else if`. It only runs if the
`if` statement before was `False`, and the new one is `True`. It checks if
6 is less than or equal to 4. That's also `False`, so we move onto the `else`
case, where we print "But this will!".

We can also do other combinations of these statements. We can chain them:

```python
if 3 == 3:
    print("This one prints")

x = 5

if 4 > 5:
    print("This won't print")
elif 5 < 5:
    print("Neither will this")
elif x != 5:
    print("And this won't")
elif x > 1:
    print("This will print!")
else:
    print("But since the above printed, this won't.")

y = 8

if y < 7:
    print("Another one that won't print")
else:
    print("And an else statement that will, right after.")
```

That's all for if statements.

### For

A `for` loop will loop over values in list. It has a friend, `range`, which
makes a list with a given length, starting at 0 and counting up. For example:

```python
for i in range(5):
    print(i)
```

Which prints:

```text
0
1
2
3
4
```

> ![IMPORTANT]
> Notice that it doesn't print 5. It's a list of _length_ 5, starting from 0,
> **not 1**. That means `range` will actually generate `[0, 1, 2, 3, 4]`, as
> shown. You can also use other lists.

```python
numbers = [0, 3, 4, 2]

for num in numbers:
    print(num)
```

Which will output:

```text
0
3
4
2
```

That's it for `for`/`in` statements.

### Match/case

This is a `match`/`case` statement:

```python
x = 4

match x:
    case 2:
        print("x is 2")
    case 4:
        print("x is 4")
    case _:
        print("x is neither 2 nor 4")
```

Which prints `x is 4`. This is shorthand for a long chain of `if`, `elif`, and
`else`.

## In the calculator

First, we'll get our input (stored in `command`), and check that it's an
`int` by using this block of code:

```python
try:
    operation = int(command)
except ValueError:
    print("Invalid operation.")
```

Next, we'll use `operation` in a `match`/`case` segment to decide what
to do, like this:

```python
match operation:
    case 1:
        a, b = get_numbers()
        ans = a + b
```

And so on. This shows our first _tuple assignment_, where we assign two variables
to each value in a tuple. I'll leave it as a challenge to write the call to
`format_answer`, and the "default" case (`_`) for if the user put in an integer,
but one that doesn't have an operation assigned to it.

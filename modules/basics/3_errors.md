# Errors

## They're kinda awesome, actually

Errors are one of the main parts where Python's simplicity shines. The messages
are clear and concise, and `try`/`except`/`finally` statements are easy to use.

### On accident

Errors can happen on accident when you write something you didn't mean to, like
a `SyntaxError`, `IndentError`, or `ValueError`. They'll usually give you a line
number, and sometimes tell you exactly what to fix. Taking a closer look at them
will tell you where these are nine times out of ten. Usually it's a colon and
an equals sign getting mixed up, or indent levels not matching what they should.
An inline debugger will give you even more help.

### On purpose

> Errors on purpose?!

Yes. Sometimes, when a user inputs something you don't want them to, you can put
your own error message using the `raise` keyword. Or, if you have a `try`/`except`
statement, you can "catch" errors that you know will happen and don't want to halt
execution of your code. This is a `try`/`except`/`finally` example:

```python
try:
    raise ValueError("Oh no!")
except ValueError:
    print("It failed, but I caught it.")
finally:
    print("This runs no matter what")

try:
    raise Exception("Oh no!")
except ValueError:
    print("This catch won't work.")
finally:
    print("But this still runs")
```

> [!WARNING]
> Don't use `try`/`catch` excessively. It's usually a sign of bad code when overused.

## Conclusion

Reading errors is a great back-pocket tool to have on hand. The purple isn't that
scary!

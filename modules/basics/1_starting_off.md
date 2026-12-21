# Starting Off

## Hello, World

It's time to get started with Python. First, open your editor and make a file
called `hello.py`. Inside it, let's put this line of code and click Run.

```python
print("Hello, World!")

```

That's what's called a hello world program. It's the first program anybody writes,
and all it does is print "Hello, World!". It simply uses the `print` function.
"Hello, World" is what's called a _string_. Strings are just strings of characters,
like "Yarn ball".

## The Calculator

I said we'd build a calculator. So let's start that. Make a folder, call it
`calculator/`, and inside, make a file called `main.py`. That'll be the code for
the calculator.
In `main.py`, we're going
to put the dashboard of our calculator. We probably want it to look like this:

```text
### CALCULATOR ###
#                #
#  1. Add        #
#  2. Subtract   #
#  3. Multiply   #
#  4. Divide     #
#                #
##################
```

You can change that if you want. The code for that specific design would be:

```python
print("""### CALCULATOR ###
#                #
#  1. Add        #
#  2. Subtract   #
#  3. Multiply   #
#  4. Divide     #
#                #
##################""")
```

Notice the usage of triple quotes ("""). Triple quotes in Python denote _multi-line
strings_. Multi-line strings are strings that span multiple lines, commonly
used for displays like this one.

## Conclusion

We've made the interface for our calculator, and we know the basics of writing Python!

# If name main

"If name main" is shorthand for this block of code:

```python
if __name__ == "__main__":
    main()
```

Which is used with a `main` function for a module that has code that shouldn't be
ran when the module is imported. It's generally considered good practice to wrap
your main running code in a `main` function to prevent accidental imports.

Constant literals are a feature of Rant, similar to [[escape sequences]], for printing series of characters without treating them like Rant syntax (i.e. tag notation). The main difference between escape sequences and constants is that constants can operate on several different character types, while escape sequences can only operate on one (with the exception of quantified random characters). Escape sequences do not work inside of constants.

##Syntax
Constants are defined by placing characters inside quotation marks.
```
"The [[[symbols]]] in this \string\ (will not) be <parsed>."
```

Quotation marks inside of a constant are represented by two consecutive quotation marks.
```
"Here are some ""quotes"" inside a constant literal."
```

This prints the following:
```
Here are some "quotes" inside a constant literal.
```
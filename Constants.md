Constants are a feature of Processus, similar to [[escape sequences]], for printing series of characters without evaluating any of them (i.e. tag notation). The main difference between escape sequences and constants is that constants can operate on several different character types, while escape sequences can only operate on one (with the exception of quantified random characters). Escape sequences do not work inside of constants.

##Syntax
Constants are defined by placing characters inside quotation marks.
```
"The [[[symbols]]] in this \constant\ (will not) be <parsed>."
```

Quotation marks inside of a constant are represented by two consecutive quotation marks.
```
"Here are some ""quotes"" inside a constant."
```

This prints the following:
```
Here are some "quotes" inside a constant.
```
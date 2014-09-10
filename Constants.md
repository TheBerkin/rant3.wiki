Constants are a feature of Manhood similar to, [[escape sequences]], that print a series of characters without evaluating any reserved characters (i.e. tag notation). The main difference with constants, however, is that it is a literal as opposed to a prefix. This means that literals can hold many characters at once. Escape sequences do not work inside constants.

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
The `src` function prints the source code of the current pattern state. It is evil. Don't use it unless you are too.

##Syntax
```
[src]
```

##Examples
**Duplicate source code**
```
[src][src]
```
Output:
```
[src][src][src][src]
```

***

**Cause a stack overflow**
```
[?[src]]
```

***

**Exponentially duplicate the source code forever**
```
[?[src][src]]
```
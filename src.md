The `src` function prints the source code of the current pattern state. It is evil. If you use it, you are also evil.

##Syntax
```
[src]
```

##Examples
**Print `[src]`**
```
[src]
```
Output:
```
[src]
```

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
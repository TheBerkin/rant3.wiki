The `src` function prints the source code of the current pattern state.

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

**Cause a stack overflow**
```
[?[src]]
```
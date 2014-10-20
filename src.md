The `src` function prints the source code of the current pattern state. It is evil. If you use it, you are also evil.

##Syntax
```
[src]
```

##Remarks
Upon using this function, the interpreter will examine the state at the top of the stack, and extract the source code that was used to compile the active token stream. The code is then printed to the current output stack. As such, because metapatterns generate their own separate code, calling `[src]` will not always return the entire source code as inputted by the user. 

Calling `src` is generally unwise, as it is easy to use in such a way that causes infinite loops, stack overflows, large memory consumption, and athlete's foot. Calling `src` several times in succession will duplicate the code several times, upon which your computer's fan will suddenly increase in speed. Your lights flicker. A wall of dark clouds suddenly cover the sun. The ground trembles beneath your chair, as your RAM maxes out and you hear the unearthly sound of Satan knocking on your door. Your lights go out, and in the dying light, your monitor bursts into flames as the souls of the dead call your name. Listen carefully, as they will be chanting the stack trace of the exception that is thus thrown.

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
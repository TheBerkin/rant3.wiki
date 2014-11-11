It is generally annoying and a waste of time to retype long queries when you want to reuse them. Rant offers query macros as a solution to a problem: you only have to define a query once, give it a name, and then reference it anywhere you want in your pattern.

A macro can be defined in one of two ways:

```
# Global macro - persists between patterns
<@x=noun-animal|person>
```
```
# Local macro - deleted after pattern finishes
<@x:noun-animal|person>
```

The `x` macro can then be referenced like so:
```
<@x>
```
which is the same as writing this:
```
<noun-animal|person>
```
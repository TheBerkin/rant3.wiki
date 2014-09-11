The `alt` function provides alternate output when a primary expression outputs nothing.

##Syntax
```
[alt @input; @alternate]
```
###Parameters
|Name|Description|
|----|-----------|
|`input`|The pattern that will be run and analyzed for length.|
|`alternate`|The alternate pattern that will be run if the input pattern prints nothing.|

##Example
The following example demonstrates how `alt` can be used to provide an alternate output.
```
[alt [chance 90]{Hello, world!}/Goodbye, world!]
```

The pattern has a 90% chance of displaying `Hello, world!`, and a 10% chance of displaying `Goodbye, world!`.

##See also
* **[any](any)**
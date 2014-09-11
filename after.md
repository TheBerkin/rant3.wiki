The `after` function specifies a pattern that will be evaluated after each repetition of the next block.

##Syntax
```
[after: @postfix-pattern]
```
###Parameters
|Name|Description|
|----|-----------|
|```postfix-pattern```|The pattern to evaluate after the content of the block element.|

##Usage
This example demonstrates how to emulate the behavior of the [[sep]] function using `after`.

**Code**
```
[rep:10][after:[notlast:,\s]]{[repnum]}
```

**Output**
```
1, 2, 3, 4, 5, 6, 7, 8, 9, 10
```

##See also
* [[before]]
* [[rep]]
* [[sep]]
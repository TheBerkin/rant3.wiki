The `arg` function allows access to arguments inside the body of a subroutine. It retrieves the argument with the specified name and inserts its value into the output. If the argument is marked as non-interpreted, it will interpret the argument and return the output.

##Syntax
```
[arg: arg-name]
```
###Parameters
|Name|Description|
|----|-----------|
|`arg-name`|The name of the argument to access.|

##Example
The following example demonstrates the usage of `arg` in a simple subroutine that takes a name and prints a greeting:
```
[$[greet:name]:
    Hello, [arg:name]!
]

[$greet:Berkin]
```

Output:
```
Hello, Berkin!
```

##See also
* [[evalarg]]
* [[sub]]
* [[call]]
The `arg` tag is used to access arguments inside the body of a subroutine. It retrieves the argument with the specified name and inserts its value into the output.

##Syntax
```
[arg <arg_name>]
```
* `arg_name` *(Interpreted)*: The name of the argument to access.

##Example
The following example demonstrates the usage of `arg` in a simple subroutine which takes a name and prints a greeting:

**Code**
```
[sub greet @name/
    Hello, [arg name]!
]

[$greet Berkin]
```

**Output**
```
Hello, Berkin!
```

##See also
* [[evalarg]]
* [[sub]]
* [[call]]
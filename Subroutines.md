Subroutines are user-created functions. They can be defined in two ways: with a body of code, or using a [metapattern](Metapatterns) to generate said code.

There are two kinds of tags for interacting with subroutines: definitions and calls.

##Syntax
All tags related to subroutines begin with the `$` symbol.

###Definitions
A subroutine definition consists of a **header**, which specified the parameters needed by the subroutine, and a **body**, which specifies the code to execute when the subroutine is called.

The header is encased in square brackets and is placed directly after the `$` symbol. Inside the brackets will go the name of the tag and the names of any parameters, structured in the same manner as a [function call](Functions#syntax). The header is then followed by a colon `:`. After the colon, the body may be defined.
```
[$[name]:
    insert code here
]

[$[name:param1;param2;...]:
    insert code here
]
```

Use the [[arg]] function to access arguments inside a subroutine body.

All arguments are, by default, interpreted. To specify that a particular argument should not be interpreted, and instead passed as raw code, prefix its name with the `@` symbol. When a non-interpreted argument is accessed, it will be interpreted and the output will be returned.

    [$[name:sometext;@somecode]:
        ...
    ]

---

If the subroutine body is to be generated from a metapattern, insert a question mark `?` after the `$` symbol at the beginning of the subroutine definition.
```
[$?[name:param1;param1;...]:
    insert metapattern here (no [?...] needed)
]
```

###Calls
Subroutine calls look exactly like function calls, except the identifier is prefixed with a `$` symbol.
```
[$sub:arg1;arg2;...]
```

##Example
The following is a simple example of a subroutine that takes a name and generates a greeting.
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
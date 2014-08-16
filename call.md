The `call` tag executes a subroutine of a given name. The subroutine must first be defined with `sub` or `isub`.

##Syntax
```
[call <sub_name>/<arg1>/...]
```
* `sub_name` *(Constant)*: The name of the subroutine.

###Shorthand call syntax
You may also call a subroutine like a regular tag by prefixing the subroutine name with `$`.

**Example**
```
[sub remove_spaces @value/[replace [arg value]/\s/]]
[$remove_spaces M a n h o o d]
```

##See also
* [[sub]]
* [[isub]]
* [[icall]]
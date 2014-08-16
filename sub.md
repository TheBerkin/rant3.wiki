The `sub` tag defines a subroutine that can be called by the `call` and `icall` tags. Subroutines will stay defined after the pattern they are contained in has finished running.

##Syntax
```
[sub <sub_header>/<sub_body>]
```
* `sub_header` *(Interpreted)*: The name of the subroutine, optionally followed by a list of parameters separated by spaces. See the "Header formatting" section below for details.
* `sub_body` *(Constant)*: The code to execute when the subroutine is called.

##Header formatting
The first argument in a subroutine definition is the header, which specifies naming information for the subroutine name and the names of any parameters required by the body. It also specifies how each argument is to be formatted.

The header is simply a list of words separated by spaces. The first word must always be the subroutine name, and anything following that is read as a parameter.
```
[sub sub_name/...]
[sub sub_name param1 param2 .../...]
```

###Constant and Interpreted parameters
All parameters are constant by default, which means that the values passed to them are read literally. Interpreted parameters will process the passed value as a pattern and store the output as the argument rather than the original input.

To specify that a parameter is interpreted, prefix it with an `@` symbol.
```
[sub example const_param @interp_param/...]
```

##Usage
The simplest way to demonstrate the functionality of subroutines is by using one to output a simple message:

**Code**
```
[sub hello/Hello from Manhood!]
[$hello]

```

**Output**
```
Hello from Manhood!
```
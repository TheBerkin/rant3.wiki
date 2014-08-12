The `cut` tag creates a substring of the input with the specified boundaries and prints it to the output.

##Syntax
```
[cut <bounds>/<input>]
```
* `bounds` *(Interpreted)*: The boundaries on which to cut the string.

    ####Formatting
    * `-`: Retrieve the whole string.
    * `min-`: Retrieve everything after index `min`.
    * `-max`: Retrieve everything before index `max`.
    * `min-max`: Retrieve everything between indices `min` and `max`.
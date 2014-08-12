The `caps` tag defines capitalization behavior for any output occurring after it.

##Syntax
```
[caps <format>]
```
* `format` *(Interpreted)*: The capitalization format to use.
    * `none`: No capitalization.
    * `lower`: Convert output to lowercase.
    * `upper`: Convert output to uppercase.
    * `proper`: Capitalize the first letter of every word.
    * `first`: Capitalize the next letter.

##Usage
The following example demonstrates the behavior of each capitalization format listed above.
```
None: Hello, world!\n
Lower: [caps lower]Hello, World!\n[caps none]
Upper: [caps upper]Hello, world!\n[caps none]
Proper: [caps proper]hello, world!\n[caps none]
First: [caps first]hello, world!
```
When run, the output should look like this:
```
None: Hello, world!
Lower: hello, world!
Upper: HELLO, WORLD!
Proper: Hello, World!
First: Hello, world!
```
The `case` function (formerly `caps`) sets the current capitalization mode for all active output channels.

##Syntax
```
[case: mode]
```
###Parameters
* **mode**: The capitalization mode to use.
    * `none`: Don't modify the output.
    * `lower`: Convert output to lowercase.
    * `upper`: Convert output to uppercase.
    * `title`: Capitalizes using Title Case.
    * `first`: Capitalize the next letter.

##Usage
The following example demonstrates the behavior of each capitalization format listed above.
```
[rep:each][sep:[case:none]\N][sync:example;ordered]
{
    None: Hello, world!|
    Lower: [case:lower]Hello, World!|
    Upper: [case:upper]Hello, world!|
    Title: [case:title]hello, world!|
    First: [case:first]hello, world!
}
```
```
None: Hello, world!
Lower: hello, world!
Upper: HELLO, WORLD!
Title: Hello, World!
First: Hello, world!
```
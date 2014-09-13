The `caps` function sets the current capitalization mode for all active output channels.

##Syntax
```
[caps: mode]
```
###Parameters
* **mode**: The capitalization mode to use.
    * `none`: Don't modify the output.
    * `lower`: Convert output to lowercase.
    * `upper`: Convert output to uppercase.
    * `word`: Capitalize the first letter of every word.
    * `first`: Capitalize the next letter.

##Usage
The following example demonstrates the behavior of each capitalization format listed above.
```
[rep:each][sep:[caps:none]\N][sync:example;ordered]
{
    None: Hello, world!|
    Lower: [caps:lower]Hello, World!|
    Upper: [caps:upper]Hello, world!|
    Word: [caps:word]hello, world!|
    First: [caps:first]hello, world!
}
```
```
None: Hello, world!
Lower: hello, world!
Upper: HELLO, WORLD!
Proper: Hello, World!
First: Hello, world!
```
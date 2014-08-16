The `charblock` tag creates a block from the provided string, where each character in the string represents a separate item. Using this tag will consume any previously defined block attributes, just like a normal block does.

##Syntax
```
[charblock <input>]
```
* `input` *(Interpreted)*: The input string to create a block from.

##Usage
This example outputs a series of vowels using `charblock`.
######Code
```
[rep 16][charblock aeiou]
```
######Output
```
aoeiaoeeaiuieoai
```
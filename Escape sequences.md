Escape sequences are a feature of Rant that allow the user to insert reserved, random, or special characters into the output with ease. Escape sequences start with a backslash `\`.

Any reserved character, such as braces, can be escaped in order to be printed to the output. Example:
```
\{This text is surrounded by braces.\}
```

##List of escape sequences
|Code|Character|
|----------|----------|
|`\a`|Indefinite article (a/an)|
|`\N`|Environment-specific newline|
|`\n`|Line feed|
|`\r`|Carriage return|
|`\0`|Null terminator|
|`\f`|Form feed|
|`\t`|Horizontal tab|
|`\v`|Vertical tab|
|`\b`|Backspace|
|`\s`|Space|
|`\c`|Random lowercase letter|
|`\C`|Random uppercase letter|
|`\d`|Random decimal digit|
|`\D`|Random nonzero decimal digit|
|`\w`|Random lowercase alphanumeric character|
|`\W`|Random uppercase alphanumeric character|
|`\x`|Random lowercase hexadecimal digit|
|`\X`|Random uppercase hexadecimal digit|
|`\uXXXX`|Unicode character (replace `XXXX` with hexadecimal code for desired character)|

##Quantifiers
An escape sequence can be instructed to output more than one of the specified character by adding a quantifier before it. A quantifier is a number that indicates the how many times to repeat the character being printed. Randomized characters like `\c` will give varied output for each repetition.

A quantifier may be added to an escape sequence by prefixing the code with an integer, followed by a comma.
```
\COUNT,CODE
```

###Examples

**Ten line feeds**
```
\10,n
```

**Random 16-character hex string**
```
\16,x
```

**Four spaces**
```
\4,s
```
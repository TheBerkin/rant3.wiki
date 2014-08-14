Escape sequences are a feature of Manhood that allow the user to insert reserved, random, or special characters into the output with ease. Escape sequences start with a backslash `\`.

Any reserved character, such as braces, can be escaped in order to be printed to the output. Example:
```
\{This text is surrounded by braces.\}
```

##List of escape sequences
|Code|Character|
|----------|----------|
|`\n`|Newline|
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
|`\x`|Random lowercase hexadecimal digit|
|`\X`|Random uppercase hexadecimal digit|
|`\uXXXX`|Unicode character (replace `XXXX` with hexadecimal code for desired character)|
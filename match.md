The `match` tag is used exclusively inside the replacement expression of a `replace` tag to access matching substrings and named capture groups.

##Syntax
```
[match <group>]
```
* `group` *(Constant, Optional)*: The name of the capture group whose value to retrieve. If excluded, the entire match is retrieved.

##Usage
The following example uses a `match` and `replace` to double all vowels in the provided string.

**Code** ([Run](http://berkin.me/manbox/#8FEF18C7ED3FD9799BECFF6F94B35C8050728C39))
```
[sub double-vowels input/
	[replace [arg input]/[AaEeIiOoUu]/[match][match]]
]

[call double-vowels/The quick brown fox jumps over the lazy dog.]
```

**Output**
```
Thee quuiick broown foox juumps ooveer thee laazy doog.
```

##See also
* **[replace](replace)**
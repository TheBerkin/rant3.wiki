The `evalarg` tag operates similarly to the [[arg]] tag, except it evaluates the argument value as a pattern.

##Syntax
```
[evalarg <arg_name>]
```
* `arg_name` *(Constant)*: The name of the argument to retrieve and evaluate.

##Usage
The following example uses `evalarg` to create a subroutine that interprets meta-patterns (patterns that generate patterns).

**Code**
```
#!text
[sub meta @pattern/
	[evalarg pattern]
]

[call meta/\[rep 2\]\[sep \\n\]\{\[rep 10\]\[sync _\/ordered\]\[sep ,\\s\][rep 10][sep \|]\{{<name>}\}\}]
```

**Output**
```
Bardia, Brad, Martha, Forbes, Fraley, Mary, Sarmad, Camara, Naveed, Adeben
Bardia, Brad, Martha, Forbes, Fraley, Mary, Sarmad, Camara, Naveed, Adeben
```

##See also
* [[arg]]
* [[call]]
* [[sub]]
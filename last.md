The `last` tag is used within repeaters to evaluate an expression only if the current iteration is the last one.

##Syntax
```
#!text
[last <expression>]
```
* `expression` *(Constant)*: The expression to evaluate if the current iteration is the last.

##Usage
The following example shows how the `last` tag can be used to insert an "and" before the last item in a list.

**Code**
```
[rep each][sync _/ordered][sep ,\s][before [last and\s]]{Moony|Wormtail|Padfoot|Prongs}
```

**Output**
```
Moony, Wormtail, Padfoot, and Prongs
```

##See also
* [[rep]]
* [[first]]
* [[middle]]
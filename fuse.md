The `fuse` tag is a formatting tag used to merge duplicate endpoints from multiple strings and concatenate the results.

##Syntax
```
[fuse <string1>/<string2>/...]
```
Takes at least two parameters. Each one is interpreted before use.

##Usage
The best way to demonstrate what `fuse` does is by using it to combine two strings, the first of which ends with the same characters as the second one starts. In this example, the letter 'a' will be used as the endpoint.

**Code** ([Run](http://berkin.me/manbox/#E7EAE8EC590715174BFA7A7966FA45E86C41ADB0))
```
[sub rand_carrier/[rep 16]{[num 0/9]}]

[sub create_queries/
	
	[isub query_a/
		\<noun with a$\/without \\s\/for [$rand_carrier]\>
	]
	
	[isub query_b/
		\<noun with ^a\/without \\s\/for [$rand_carrier]\>
	]
]

[rep 4][sep \n]
{
	[$create_queries]
	'[$query_a]' + '[$query_b]' -\> '[fuse [$query_a]/[$query_b]]'
}
```

**Output**
```
'uvula' + 'asshole' -> 'uvulasshole'
'vodka' + 'afro' -> 'vodkafro'
'bra' + 'avocado' -> 'bravocado'
'pizza' + 'armpit' -> 'pizzarmpit'
```
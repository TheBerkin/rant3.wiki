The `replace` tag takes an interpreted input, replaces occurrences of a specific pattern with the provided expression, and outputs the result. The replacement expression may use the `match` tag to access matching substrings and capture groups in order to perform operations on them.

##Syntax
```
[replace <input>/<regex>/<replacement>]
```
* `input` *(Interpreted)*: The input to process.
* `regex` *(Constant)*: The regular expression to search the input with. Uses the .NET regex flavor.
* `replacement` *(Constant)*: The pattern to replace matches with. It is interpreted once per match.

##Usage
The following demonstrates an example of how `replace` can be used to introduce stuttering into a sentence.

**Code** ([Run](http://berkin.me/manbox/#48CCAD54158579BD3F3ABF879F909B749CA29807))
```
[sub stutter input/
	[replace [arg input]/
		(?<prev>(^|"|\s))(?<letter>[PpGgBbMmNnTtFfCc])/
			[match prev][rep {1|2}-3][sep -]{[match letter]}
	]
]


[$stutter "Potter,"] stammered Professor Quirrell, grasping Harry's hand, [$stutter "can't tell you how pleased I am to meet you."]
```

**Output**
```
"P-Potter," stammered Professor Quirrell, grasping Harry's hand, "c-can't t-tell you how p-p-pleased I am to m-m-meet you."
```

##See also
* **[match](match)**
* **[replacei](replacei)**
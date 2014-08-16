The `pick` tag is used for making weighted selections, also known simply as "pickers". There are two tags specifically designed for use in picker code: [`to`](to) and [`past`](past).

A picker generates a random number between one and a maximum value specified by the user. The body executes specific expressions for different possible ranges of the number, using `to` and `past`.

##Syntax
```
[pick <max>/<body>]
```
* `max` *(Interpreted)*: The maximum value that the picker number can be.
* `body` *(Constant)*: The code body of the picker, which contains the possible selections. This expression will immediately return upon the first satisfied condition it comes across.

##Usage
The following demonstrates basic usage of `pick` with two options, weighted 10% and 90%.

**Code**
```
[rep 32][sep \n]
{
	[pick 100/		``Pick a number from 1 to 100``		
		[to 10/10%]	``Is the number between 1 and 10?``
		[past 10/90%]	``Is the number over 10?``
		
		``Tag will return immediately after first satisfied condition``
	]
}
```

**Output**
```
90%
90%
90%
90%
90%
10%
90%
90%
90%
90%
10%
90%
90%
10%
90%
90%
90%
90%
90%
90%
10%
90%
90%
90%
90%
10%
90%
90%
90%
90%
90%
90%
```

##See also
* [[to]]
* [[past]]
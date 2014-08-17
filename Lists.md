Lists are collections of strings that can be created, manipulated, and read from within patterns.

##List types
There are two types of lists:

* **Local**: Local lists are destroyed after the pattern is finished working.
* **Global**: Global lists persist between patterns.

##List tags
These tags are used for accessing lists:

* [[lst]]
* [[lstadd]]
* [[lstaddi]]
* [[lstclear]]
* [[lstpop]]
* [[lstpopi]]
* [[lstpeek]]
* [[lstpeeki]]
* [[lstget]]
* [[lstgeti]]
* [[lstremove]]
* [[lstblock]]
* [[lstcopy]]
* [[lstcount]]

##Using lists
The first step to using a list is to create a list object. This is done using the [`lst`](lst) tag.
```
[lst myList/global]
```

Once you have a list created, you can begin adding things to it.
```
[rep 4]{[lstaddi myList/<name>]}
```

You can access items using a lot of different tags, but for purposes of demonstration, this example uses the [`lstblock`](lstblock) tag to read the list like a block:
```
[rep each][sync _/ordered][sep ,\s][lstblock myList]
```

The output will look something like this (assuming you have loaded ManDic):
```
Dorsey, Fisher, Brenton, Burton
```

To the `lstblock` tag, the list looks like `{Dorsey|Fisher|Brenton|Burton}`. Since the names were interpreted upon being added (thanks to [`lstblocki`](lstblocki)), the names will be the same every time the items are accessed. This features makes lists handy for storing sets of commonly used strings, such as character names.

##Example
To understand further how lists behave, consider this example, where a list object is enumerated every time something is added to it:
######Code
```
`` Create a new list ``
[lst a/local]

`` Repeat 10 times with a newline separator ``
[rep 10][sep \n]
{
	`` Add a name to the list ``
	[lstaddi a/<name>]
	
	`` Enumerate the list and print it like a JSON array ``
	a : \[ [sync _/ordered][before "][after "][rs each/,\s][lstblock a] \]
	
	[reset _] `` Reset the synchronizer to ensure correct print order ``
}
```
######Output
```
a : [ "Bradley" ]
a : [ "Bradley", "Edward" ]
a : [ "Bradley", "Edward", "Brett" ]
a : [ "Bradley", "Edward", "Brett", "Fluffy" ]
a : [ "Bradley", "Edward", "Brett", "Fluffy", "Shonuff" ]
a : [ "Bradley", "Edward", "Brett", "Fluffy", "Shonuff", "Emerson" ]
a : [ "Bradley", "Edward", "Brett", "Fluffy", "Shonuff", "Emerson", "Tim" ]
a : [ "Bradley", "Edward", "Brett", "Fluffy", "Shonuff", "Emerson", "Tim", "Kanaifu" ]
a : [ "Bradley", "Edward", "Brett", "Fluffy", "Shonuff", "Emerson", "Tim", "Kanaifu", "Byron" ]
a : [ "Bradley", "Edward", "Brett", "Fluffy", "Shonuff", "Emerson", "Tim", "Kanaifu", "Byron", "Darrel" ]
```
Tags provide the majority of functionality in Manhood. They perform various tasks, from applying formatting to text to synchronizing block selections.

##Format
All tags use one of the following formats:
```
#!text
[tagname]

[tagname arg]

[tagname arg1/arg2/...]
```

##Usage
Tags may be inlined in the middle of text or placed on their own line. They can go anywhere you want, and will only activate once the interpreter reads up to the place the tag resides. Here are a couple of examples to illustrate this:

**Code**
```
#!text
[caps lower]I Am Speaking Quietly. [caps upper]I Am Yelling Loudly!

```

**Output**
```
#!text
i am speaking quietly. I AM YELLING LOUDLY!
```

**Code**
```
#!text
[rep 10]
[sep ,\s]
{<noun.plural>}!

```

**Output**
```
#!text

toilets, robots, cocktails, men, motorcycles, velociraptors, cannons, bread, boots, enigmas!
```

##List of tags

###Formatting

* **[caps](caps)**
* **[fuse](fuse)**
* **[replace](replace)**
* **[match](match)**
* **[cut](cut)**

###Output Conditionals
* **[alt](alt)**
* **[any](any)**

###Flags
* **[define](define)**
* **[undef](undef)**
* **[ifdef](ifdef)**
* **[ifndef](ifndef)**
* **[else](else)**

###Generators

* **[num](num)**
* **[string](string)**

###Weighted selection
* **[pick](pick)**
* **[to](to)**
* **[past](past)**

###Block attributes

* **[sync](sync)**
* **[chance](chance)**
* **[rep](rep)**
* **[sep](sep)**
* **[rs](rs)**
* **[before](before)**
* **[after](after)**

###Context level manipulation
* **[up](up)**

###Repeater conditionals
* **[even](even)**
* **[odd](odd)**
* **[first](first)**
* **[last](last)**
* **[notfirst](notfirst)**
* **[notlast](notlast)**
* **[middle](middle)**
* **[notmiddle](notmiddle)**

###Repeater stats
* **[repnum](repnum)**
* **[repindex](repindex)**
* **[repcount](repcount)**
* **[reprem](reprem)**
* **[repdepth](repdepth)**

###Lists
* **[lst](lst)**
* **[lstadd](lstadd)**
* **[lstaddi](lstaddi)**
* **[lstclear](lstclear)**
* **[lstpop](lstpop)**
* **[lstpopi](lstpopi)**
* **[lstpeek](lstpeek)**
* **[lstpeeki](lstpeeki)**
* **[lstget](lstget)**
* **[lstgeti](lstgeti)**
* **[lstremove](lstremove)**
* **[lstblock](lstblock)**
* **[lstcopy](lstcopy)**
* **[lstcount](lstcount)**

###Subroutines

* **[call](call)**
* **[icall](icall)**
* **[sub](sub)**
* **[isub](isub)**
* **[arg](arg)**
* **[evalarg](evalarg)**

###Synchronization

* **[br](br)**
* **[ub](ub)**
* **[reseed](reseed)**
* **[reset](reset)**
* **[pin](pin)**
* **[unpin](unpin)**
* **[step](step)**
* **[desync](desync)**

###Output control

* **[out](out)**
* **[dump](dump)**

###Debugging

* **[return](return)**
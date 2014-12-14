This article lists and explains common terms used in Rant.

###Block
A closed section of a pattern that can contain multiple distinct bodies of code, one of which is randomly chosen for execution (unless otherwise specified using block attributes).

###Block attributes
Modifiable properties, such as repetition count and selection behavior, which will be applied to the next block.

###Channel
A single output stream from a pattern.

###Constant literal
Similar to C#'s verbatim strings, [[constant literals]] allow series of characters to be printed explicitly as shown. Double quotes are the only exception: they must be doubled to show up in the string.

###Flag
A named boolean value that can be toggled on or off to control execution of parts of a pattern.

###List
A mutable collection of strings.

###Marker
A location in generated output that can be used to count characters between two points. Created using the [`mark`](mark) function.

###Metapattern
A pattern that is interpreted twice; in other words, it is interpreted, and then the output is interpreted again.

###Pattern
Code written in Rant.

###Query
A function that searches an external dictionary according to a set of criteria and returns a random entry from the pool of results.

###Repeater
A block affected by the [`rep`](rep) function.

###Replacer
A specialized function that uses a regular expression to replace parts of an output before it is printed.

###Subtype
A specific term in a dictionary entry (e.g. singular vs. plural noun).

###Synchronizer
A block attribute that affects element selection behavior. Handled by the [`x*`](x) function family.

###Target
An location in generated output that can be modified using functions like [`send`](send) and [`osend`](osend).
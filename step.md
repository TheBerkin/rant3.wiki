The `step` function iterates a synchronizer. It is typically used with pinned synchronizers, to allow multiple uses of the same index before continuing.

##Syntax
```
[step: synchronizer-id]
```
###Paarameters
* **synchronizer-id**: The ID of the synchronizer to iterate.

##Usage
The following code shows an example scenario in which a block is only allowed to iterate by random chance. This results in each of the block's values being repeated a varying number of times.

**Code**
```
[pin:example]
[rep:48][sep:[chance:10]{[step:example]\s}]
{
	[sync:example;ordered]{A|B|C|D|E|F|G|H}	
}
```
```
AAAAAAAAAA BBBBBB CCCCCC DDDDD EEEE FFFFFFFFFFFF GGG HH
```

##See also
* [[xpin]]
* [[xunpin]]
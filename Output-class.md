#Output class
Represents a collection of output channel values returned from Manhood.

##Syntax
```cs
public sealed class Output : IEnumerable<Channel>
```

##Properties
|Name|Description|Type|
|----|-----------|----|
|MainValue|The output string of the "main" channel.|`string`|

##Methods
|Name|Description|Returns|
|----|-------|-----------|
|GetEnumerator|Returns an enumerator that iterates through the channels in the collection.|`IEnumerator<Channel>`|
|ToString|Returns the output string of the "main" channel.|`string`|
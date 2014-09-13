Represents a runtime error raised by the Processus engine.

##Syntax
```cs
public sealed class Processus Exception : Exception
```

##Properties
Properties of `System.Exception` not modified by `ProcessusException` are excluded from this list.

|Name|Description|Type|
|----|-----------|----|
|Line|The line on which the error occurred.|`int`|
|Column|The column on which the error occurred.|`int`|
|Index|The character index on which the error occurred.|`int`|
|Length|The length of the substring in which the error occurred.|`int`|
|Code|The source of the error.|`string`|
|Message|(From `Exception`) Gets a message that describes the current exception.|`string`|

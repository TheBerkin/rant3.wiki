Represents a collection of named, queryable dictionaries. This is the default vocabulary type used by Rant.

##Syntax
```cs
public sealed class RantVocabulary : IRantVocabulary
```

##Methods
|Name|Description|Returns|
|----|-----------|-------|
|AddDictionary|Adds a new RantDictionary object to the collection.|`void`|
|Query|Queries the vocabulary according to the specified criteria and returns a random match.|`string`|
|FromDirectory|*(Static)* Loads all dictionary (.dic) files from the specified directory and returns a RantVocabulary object that contains the loaded dictionaries.|`RantVocabulary`|
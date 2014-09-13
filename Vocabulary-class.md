Represents a collection of named, queryable dictionaries. This is the default vocabulary type used by Processus.

##Syntax
```cs
public sealed class Vocabulary : IVocabulary
```

##Methods
|Name|Description|Returns|
|----|-----------|-------|
|AddDictionary|Adds a new Dictionary object to the collection.|`void`|
|Query|Queries the vocabulary according to the specified criteria and returns a random match.|`string`|
|FromDirectory|*(Static)* Loads all dictionary (.dic) files from the specified directory and returns a Vocabulary object that contains the loaded dictionaries.|`Vocabulary`|
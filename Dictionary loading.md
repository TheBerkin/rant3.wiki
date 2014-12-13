In order to insert random words into patterns, Rant requires a dictionary. The API provides two methods of adding dictionary data to an `RantEngine` instance: using the built-in [`RantDictionary`](RantDictionary class) type, or implementing a custom dictionary using the [`IRantDictionary`](IRantDictionary interface) interface.

#Loading dictionaries from a directory
The `RantEngine` class provides two constructors for loading dictionary (*.dic) files from a directory.
```cs
public RantEngine(string vocabularyPath)
```
* `vocabularyPath`: The path to the dictionary files to load.

```cs
public RantEngine(string vocabularyPath, NsfwFilter filter)
```
* `vocabularyPath`: The path to the dictionary files to load.
* `filter`: The filtering option to apply when loading the files.
    * `NsfwFilter.Allow`: Load all entries.
    * `NsfwFilter.Disallow`: Do not load entries marked as NSFW.

###Example
The following example code loads vocabulary from a directory named `dictionary`, and then queries the `noun` list.
```cs
var engine = new RantEngine("dictionary");
Console.WriteLine(engine.Do("John has [num:2;10] <noun.plural>"));
```
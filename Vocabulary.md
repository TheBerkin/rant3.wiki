In order to insert random words into patterns, Manhood requires a **vocabulary**, or collection of dictionaries. The API provides two methods of adding vocabulary to an `Engine` instance: using the built-in [`Vocabulary`](Vocabulary class) type, or implementing a custom vocabulary using the [`IVocabulary`](IVocabulary interface) interface.

#Loading vocabulary from a directory
The `Engine` class provides two constructors for loading dictionary (*.dic) files from a directory.
```cs
public Engine(string vocabularyPath)
```
* **vocabularyPath**: The path to the dictionary files to load.

```cs
public Engine(string vocabularyPath, NsfwFilter filter)
```
* **vocabularyPath**: The path to the dictionary files to load.
* **filter**: The filtering option to apply when loading the files.
    * `NsfwFilter.Allow`: Load all entries.
    * `NsfwFilter.Disallow`: Do not load entries marked as NSFW.

###Example
The following example code loads vocabulary from a directory named `vocab`, and then queries the `noun` list.
```cs
var engine = new Manhood.Engine("vocab");
Console.WriteLine(engine.Do("John has [num:2;10] <noun.plural>"));
```
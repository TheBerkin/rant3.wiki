##Basic usage
To use Rant, you must create a `RantEngine` object. The `RantEngine` class stores objects such as subroutines and variables created by your patterns. It also loads dictionaries and provides the methods for actually running patterns.
```cs
var rant = new RantEngine("my_dictionary_dir");
```
Once you have this set up, you can start generating text! The quickest way to do this is with the `RantEngine.Do` method:
```cs
string output = rant.Do(@"[case:first][rep:3][sep:,\s][before:[last:and\s]]{\a <noun-animal|person|job>} walk into a bar...");
Console.WriteLine(output); // A squirrel, a mailman, and a donkey walk into a bar...
```
It's that simple.

##Making a REPL
A simple REPL (Read-Evaluate-Print Loop) can be set up in a few lines of code. Create a new console application and use the following code in your `Main` method:
```cs
private static void Main(string[] args)
{
    RantEngine engine = new RantEngine(Directory.Exists("dictionary") ? "dictionary" : String.Empty);
    while(true)
    {
        try
        {
            Console.Write("R> ");
            Console.WriteLine(engine.Do(Console.ReadLine()));
        }
        catch (Exception e)
        {
            Console.ForegroundColor = ConsoleColor.Red;
            Console.WriteLine(e.Message);
            Console.ResetColor();
        }
    }
}
```

If the working directory contains a folder named "dictionary", the engine will load any dictionary files inside of it. This will allow usage of queries.


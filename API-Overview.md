This page goes over basic usage of the Manhood API in C#, and provides further reading on different parts of the API.

##Basic setup
A simple REPL (Read-Evaluate-Print Loop) can be set up in a few lines of code. Create a new console application and use the following code in your `Main` method:
```cs
private static void Main(string[] args)
{
    Engine manhood = new Engine(Directory.Exists("dictionary") ? "dictionary" : String.Empty);
    while(true)
    {
        try
        {
            Console.Write("manhood> ");
            Console.WriteLine(manhood.Do(Console.ReadLine()));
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
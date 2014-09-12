If the Manhood engine encounters a syntax error, or other kind of problem with the pattern, it will throw a [`ManhoodException`](ManhoodException class). This class contains very helpful information for locating where the error occurred, including the line number, column, and source pattern.

#Handling errors
The easiest way to handle Manhood errors is to wrap your `Do` and `DoFile` calls in a try/catch block.
```cs
var engine = new Manhood.Engine();
try
{
    Console.WriteLine(engine.Do("[invalid_tag]"));
}
catch(ManhoodException ex)
{
    Console.WriteLine(ex.Message);
}
```
This code will throw a syntax error and print it to the console:
```
(Ln 1, Col 2) - The tag 'invalid_tag' does not exist.
```
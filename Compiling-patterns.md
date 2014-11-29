Rant compiles patterns to a token stream before interpreting them. If you use a particular pattern frequently, you can compile it into a `RantPattern` object before passing it to the engine, which avoids the need to recompile the code on each execution:

```cs
RantPattern pattern = RantPattern.FromString(@"The <adj> <adj> <noun-animal::!a> <verb.ed-move> over the <adj> <noun-animal::!a>.");
```

The `pattern` can then be used in place of the raw string in `Do` calls:
```cs
var rant = new RantEngine("dictionary");
var output = rant.Do(pattern); // The moist drooling parrot jumped over the flappy flamingo.
```
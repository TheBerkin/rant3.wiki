The `last` function evaluates a pattern only if the current repeater iteration is the last one.

##Syntax
```
[last: @pattern]
```
###Parameters
* **pattern**: The pattern to evaluate if the current iteration is the last.

##Usage
The following example shows how the `last` function can be used to insert an "and" before the last item in a list.

```
[rep:each]
[sync:list;ordered]
[sep:,\s]
[before:[last:and\s]]
{Moony|Wormtail|Padfoot|Prongs}
```
```
Moony, Wormtail, Padfoot, and Prongs
```

##See also
* [[rep]]
* [[first]]
* [[middle]]
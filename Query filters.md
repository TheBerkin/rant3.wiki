Queries have numerous operators for refining searches to more specific criteria.

##- operator

The class filter operator (`-`) is used to restrict query results to only entries within or outside a specific class. The class name is specified after the operator, like this:

```
<noun-vehicle>
```

This restricts the results of `<noun>` to only entries belonging to the `vehicle` class.

***

To specify that the results should not belong to a specific class, prefix the class name with an exclamation point (`!`), like so:

```
<noun-!vehicle>
```

This will pick any noun not belonging to the `vehicle` class.

***

Additionally, class inclusion filters may be chained to create more specific searches, as in this example:

```
<verb-transitive-motion-violent>
```

This query will return a transitive verb describing a violent motion, such as "slap" or "kick".

***

The surprises don't end there. Class filters can also pick between several classes, separated by pipes (`|`). An example of this can be seen here:

```
<noun-animal|person>
```

This query will return a noun belonging to either the `animal` or `person` class.

##? operator
The whitelist filter operator (`?`) restricts query results to only those that match the specified [regular expression](regular expressions). The regular expression is placed directly after the operator, as seen here:
```
<noun?//^c//i>
```

This query returns a noun beginning with the letter C.

##?! operator
The blacklist filter operator (`?!`) restricts query results to only those that do not match the specified regular expression. Similar to the whitelist filter, the regular expression is placed directly after the operator, like this:
```
<noun?!//e//>
```

This query returns a noun that does not contain the letter E.
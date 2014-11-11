The class inclusion filter operator (`-`) is used to restrict query results to only entries belonging to the specified class. The class name is specified after the operator, like this:

```
<noun-vehicle>
```

This restricts the results of `<noun>` to only entries belonging to the `vehicle` class.

***

Additionally, class inclusion filters may be chained to create more specific searches, as in this example:

```
<verb-transitive-motion-violent>
```

This query will return a transitive verb describing a violent motion, such as "slap" or "kick".
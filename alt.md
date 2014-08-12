The `alt` tag provides alternate output when a primary expression outputs nothing.

##Syntax
```
[alt <primary>/<alternate>]
```
* `primary` *(Constant)*: The first expression that will be interpreted.
* `alternate` *(Constant)*: The expression that will be interpreted if the first one outputs nothing.

##Usage
The following example demonstrates how an `alt` tag can be used to provide an alternate output when a block marked with a [`chance`](chance) attribute is skipped.

**Code**
```
[alt [chance 90]{Primary}/Alternate]
```

##See also
* **[any](any)**
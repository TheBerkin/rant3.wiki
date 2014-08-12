The `any` tag evaluates a secondary expression if a primary expression provides an output. If the primary expression outputs nothing, the secondary expression is ignored.

##Syntax
```
[any <primary>/<secondary>]
```
* `primary` *(Constant)*: The first expression to evaluate.
* `secondary` *(Constant)*: The expression to evaluate if the primary expression provides output.

##See also
* **[alt](alt)**
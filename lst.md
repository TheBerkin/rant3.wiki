The `lst` tag creates a new [list object](Lists) with the specified persistence.

##Syntax
```
[lst <name>/<persistence>]
```
* `name` *(Interpreted)*: The name to assign to the list.
* `persistence` *(Interpreted)*: The persistence mode to assign to the list.
    * `local`: Destroy the list after the pattern finishes running.
    * `global`: Keep the list in memory after the pattern finishes, so that other patterns may access it.
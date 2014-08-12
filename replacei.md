The `replacei` tag is the case-invariant version of the [`replace`](replace) tag.

##Syntax
```
[replacei <input>/<regex>/<replacement>]
```
* `input` *(Interpreted)*: The input to process.
* `regex` *(Constant)*: The regular expression to search the input with. Uses the .NET regex flavor.
* `replacement` *(Constant)*: The pattern to replace matches with. It is interpreted once per match.

##See also

* **[[replace]]**
* **[[match]]**
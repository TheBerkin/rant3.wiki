The `out` tag is used to direct pattern output to different channels, as well as specify channel visibility.

##Syntax
```
[out <channel_name>/<mode>]
```
* `channel_name` *(Interpreted)*: The name of the channel. Cannot contain spaces or special characters other than `-` or `_`.
* `mode` *(Interpreted)*: The mode to place the channel in.
    * `public`: Prints to itself and `main`.
    * `private`: Prints only to itself.
    * `internal`: Prints only to itself and any parent internal channels.
    * `off`: Turns off writing to the channel.

##Usage
By default, Manhood's internal channel stack contains a public channel named `main` at the base, which cannot be modified. This is the only place output will go if code is outside any `out` tags. Below can be seen a basic example of this behavior:

**Code**
```
This is contained in the "main" channel.
```

**Output**
```
main =
This is contained in the "main" channel.
```

Other public channels also write to `main` as well as themselves:

**Code**
```
[out other/public]This is written to "main" and "other".
```

**Output**
```
main =
This is written to "main" and "other".

other =
This is written to "main" and "other".
```

Activating a private channel before any input will cause output to be redirected to only that channel:

**Code**
```
[out secret/private]This text is secret.
```

**Output**
```
secret =
This text is secret.
```

Disabling a private channel will bring focus back to `main`:

**Code**
```
[out secret/private]This is hidden from "main".[out secret/off]This is written to "main".
```

**Output**
```
secret =
This is hidden from "main".

main =
This is written to "main".
```

Internal channels are like private channels, but they also can be written to by any internal channels activated after them:

**Code**
```
Public Text.
[out a/internal]Internal Text from A. [out b/internal]Internal Text from B.[out b/off][out a/off]

```

**Output**
```
main =
Public Text.

a =
Internal Text from A. Internal Text from B.

b =
Internal Text from B.
```

Channel output doesn't have to be written all in one go. Channel activity can be interleaved if needed:

**Code**
```
[out fruit/private]Apples, [out veg/private]Carrots. [out veg off]Oranges. [out veg/private]Peas.

```

**Output**
```
fruit =
Apples. Oranges.

veg =
Carrots. Peas.
```

##Restrictions
Using the `out` tag inside an interpreted tag parameter has no effect, as they only use the `main` channel to assign their values.

##See also
* [[dump]]
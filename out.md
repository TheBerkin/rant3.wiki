The `out` function opens a new channel with the specified visibility and pushes it to the active channel stack.

##Syntax
```
[out: channel-name; channel-visibility]
```
###Parameters
* **channel-name**: The name of the channel.
* **channel-visibility**: The visibility of the channel on the stack.
    * `public`: Prints to itself and `main`.
    * `private`: Prints only to itself.
    * `internal`: Prints only to itself and any "internal" channels opened directly before it.

##Usage
By default, Manhood's internal channel stack contains a public channel named `main` at the base, which cannot be modified or removed. All output not explicitly assigned to a channel will be printed to `main` by default.

Consider the following example:
```
This is contained in the "main" channel.
```

The produces one output channel:

**main**:
```
This is contained in the "main" channel.
```
***
Other public channels also write to `main` as well as themselves:

```
[out:other;public]This is written to "main" and "other".
```

**main**
```
This is written to "main" and "other".
```
**other**
```
This is written to "main" and "other".
```
***
Opening a private channel before any input will cause output to be redirected to only the private channel:
```
[out:secret;private]This text is secret.
```
**secret**
```
This text is secret.
```
***
Closing a private channel will bring focus back to `main`:

```
[out:secret;private]This text is secret.[close:secret]This text is not very secret at all.
```
**secret**
```
This text is secret.
```
**main**
```
This text is not very secret at all.
```
***
Internal channels are like private channels, but printing to them will also print to any internal channels opened directly before them.

```
Public Text.
[out:A;internal]Internal Text from A. [out:B;internal]Internal Text from B.
```
**main**
```
main =
Public Text.
```
**A**
```
Internal Text from A. Internal Text from B.
```
**B**
```
Internal Text from B.
```
***
Channel output doesn't have to be written all in one go. Channel activity can be interleaved if needed:

```
[out:fruit;private]Apples, [out:veg;private]Carrots. [close:veg]Oranges. [out:veg;private]Peas.
```
**fruit**
```
Apples. Oranges.
```
**veg**
```
Carrots. Peas.
```

##Restrictions
Using the `out` tag inside an function argument has no effect, as they only use the `main` channel for their values.

##See also
* [[close]]
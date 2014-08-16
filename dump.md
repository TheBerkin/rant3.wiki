The `dump` tag inserts the content of a channel into the output.

##Syntax
```
[dump <channel_name>]
```
* `channel_name` *(Interpreted)*: The name of the channel whose content will be dumped.

##Usage
The following example writes to a private channel and then dumps its contents into the `main` channel:

**Code**
```
[out secret/private]The quick brown fox jumps over the lazy dog.[out secret/off]
[dump secret]
```

**Output (secret)**
```
The quick brown fox jumps over the lazy dog.
```

**Output (main)**
```
The quick brown fox jumps over the lazy dog.
```

##See also
* [[out]]
The `mark` function places a marker with the specified name at the current writer position in all open channels.

##Syntax
```
[mark: marker-name]
```

###Parameters
* **marker-name**: The name of the marker to create.

##Example
The following example uses two markers and the [[dist]] function to measure the length of a string:
```
[mark:a]<noun-animal>[mark:b] \(Length: [dist:a;b]\)
```

This will give an output similar to this:
```
giraffe (Length: 7)
```
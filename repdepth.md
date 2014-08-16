The `repdepth` tag outputs the number of currently active repeaters. This is especially useful when it is necessary to know if a repeater is nested inside another repeater.

##Syntax
```
[repdepth]
[rd]
```

##Usage
This pattern demonstrates how `repdepth` behaves at different levels inside of three nested blocks:
######Code
```
[rep 3][sep \n]
{
	[repdepth], [rep 3][sep ,\s]
	{
		[repdepth], [rep 3][sep ,\s]
		{
			[repdepth]
		}
	}
}
```
######Output
```
1, 2, 3, 3, 3, 2, 3, 3, 3, 2, 3, 3, 3
1, 2, 3, 3, 3, 2, 3, 3, 3, 2, 3, 3, 3
1, 2, 3, 3, 3, 2, 3, 3, 3, 2, 3, 3, 3
```

##Notes
You may use the [`up`](up) tag to change the repeater that `repdepth` refers to.

##See also
* [[rep]]
* [[repnum]]
* [[repindex]]
* [[repcount]]
* [[reprem]]
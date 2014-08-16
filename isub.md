The `isub` tag defines a subroutine similarly to how `sub` does, except it uses an interpreted argument to generate the code body. This feature allows quite complex patterns to be created using much less code.

##Syntax
```
[isub <sub_header>/<sub_body>]
```
* `sub_header` *(Interpreted)*: The name of the subroutine, optionally followed by a list of parameters separated by spaces. See the "Header formatting" section [here](sub#header-formatting) for details.
* `sub_body` *(Interpreted)*: The pattern to generate the subroutine code with.

##Usage
A great example of `isub`'s power can be seen in the code below, which generates a block with four names in it, then displays them several times:

**Code**
```
[isub people/
{
	\{
		[rep 4][sep \|]
		{
			<name>
		}
	\}
}]

[rep 4][sep \n]
{
	[rep 4][sep ,\s][sync people_sync/cdeck][call people]
}

```

**Output**
```
Benson, Brenton, Barrett, Daughtry
Benson, Brenton, Barrett, Daughtry
Benson, Brenton, Barrett, Daughtry
Benson, Brenton, Barrett, Daughtry
```
Flags are stateless, named entities globally stored by a `Engine` object. They can be defined, undefined, and used to control the flow of patterns. They are functionally similar to boolean values, except instead of storing "true" or "false" explicitly, their value is implied through their existence.

##Flag manipulation
Functions which are involved with using and manipulating flags:

|Name|Description|
|----|-----------|
|[[define]]|Defines a flag of the specified name.|
|[[undef]]|Undefines a flag of the specified name.|
|[[ifdef]]|Executes a pattern if a specific flag exists.|
|[[ifndef]]|Executes a pattern if a specific flag does not exist.|
|[[else]]|Executes a pattern if the previous `ifdef` or `ifndef` function failed.|
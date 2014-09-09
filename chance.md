The `chance` tag is a block attribute tag that specifies the probability that the next block will be processed.

##Syntax
```
[chance:<percent>]
```
###Parameters
|Name|Interpreted|Description|
|----|:--:|-----------|
|`percent`|Yes|The likelihood, in percents, that the next block will be read.|

##Usage
The following example demonstrates the statistical difference between a low-chance block and a high-chance block.
```
[rep:50]
{
    Always.[chance:50]{ Sometimes.}[chance:10]{ Seldom.}\n
}
```
When run, the output may vary, but if you're lucky you should be able to quickly spot the difference in frequency between the "Always" (100%), "Sometimes" (50%), and "Seldom" (10%) blocks. Here is an example of an output:
```
Always. Sometimes.
Always.
Always.
Always.
Always.
Always. Sometimes.
Always.
Always.
Always.
Always. Sometimes.
Always. Sometimes.
Always.
Always. Sometimes.
Always.
Always. Sometimes.
Always. Sometimes.
Always.
Always. Seldom.
Always.
Always. Sometimes. Seldom.
Always. Sometimes.
Always. Sometimes.
Always. Sometimes.
Always.
Always. Sometimes.
Always.
Always. Sometimes.
Always.
Always. Seldom.
Always. Sometimes.
Always.
Always. Sometimes.
Always. Sometimes.
Always. Sometimes.
Always. Sometimes. Seldom.
Always.
Always.
Always. Sometimes. Seldom.
Always. Sometimes.
Always. Sometimes.
Always.
Always. Sometimes.
Always.
Always. Sometimes.
Always. Sometimes.
Always.
Always. Sometimes.
Always.
Always.
Always. Sometimes.
```
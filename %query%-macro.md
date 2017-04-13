
The syntax of List call is:
***
**%list=**\<_attribute_\> **@template**=\<template name\> 
[**@parameters=**\<_parameter 1_\>[, \<_parameter N_]] 
[**@separator=**\<_separator_\>] 
[(\<_conditions_\>)]
%
***
Where:
* _**attribute**_ is one of the collection type attributes of the current element e.g. Elements
* _**template name**_ is name of template file without path and extension.
* _**parameter 1..9**_ (optional) can be any expression e.g. attribute name, string literal, function call. Parameters can be referenced in the called template as **$1**, **$2**,…,**$9**.
* _**separator**_ (optional) is a string literal will be inserted after each execution. 
**Default** is “\r\n”
* _**conditions**_ (optional) are the same conditions used in the IF statements. Element in scope for these conditions is the currently processed element from the collection provided by <attribute>.

![SQL Query to select target tables](images/TargetTableQuery.png)
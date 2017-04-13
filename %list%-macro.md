### Purpose

### Syntax
***
**%list=**\<_attribute_\> **@template**=\<template\>   
[**@parameters=**\<_parameter 1_\>[, \<_parameter N_]]   
[**@separator=**\<_separator_\>]   
[(\<_filtering condition_\>)]  
**%**
***
where:
| Syntax Element | Description |
| --- | --- |
|_**attribute**_| The collection type attribute of the current element e.g. Elements.|
|_**template**_| The name of a template file without path and extension.
|_**parameter 1..9** (optional)| can be any expression e.g. attribute name, string literal, function call.Parameters can be referenced in the called template as **$1**, **$2**,…,**$9**.|
* _**separator**_ (optional) is a string literal will be inserted after each execution.    
**Default** is “\r\n”
* _**filtering condition**_ (optional) are the same conditions used in the **%if%** statements.   
The element in scope for these conditions is the currently processed element from the collection provided by <attribute>.

The *%list%* macro sets two local variables:

* **$COUNT** - the total number of elements processed by macro
* **$CURRENT** - the number of the element is currently processed by the template

![SQL Query to select target tables](images/TargetTableQuery.png)
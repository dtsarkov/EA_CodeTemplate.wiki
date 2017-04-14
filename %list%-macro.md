### Purpose
Iterates through a set of elements that are contained in the element's collection attribute.

### Syntax
___
**%list=**\<_attribute_\> **@template**=\<template\> [**@parameters=**\<_parameter 1_\>[, \<_parameter N_]] [**@separator=**\<_separator_\>] [(\<_filtering condition_\>)] **%**
___
where:

| Syntax Element | Description |
| --- | --- |
|_**attribute**_| The collection type attribute of the current element e.g. Elements.|
|_**template**_| The name of the template file without path and extension that will be executed for each element from the collection.|
|_parameter 1..N (optional)| An expression or comma-separated list of expressions that are evaluated and passed to the _**template**_ as parameters. They can be referenced in the called _**template**__ as **$1**, **$2**,…,**$N**.|
|_separator_ (optional)| The string that will be inserted after each execution.|
|_filtering condition_ (optional)| An condition expression that will be evaluated for each element from the collection. The element in scope for the condition is the currently processed element.The _**template**_ will be executed only if the condition evaluates to TRUE.|

### Usage Notes

The *%list%* macro sets two local variables:

* **$COUNT** - the total number of elements processed by macro
* **$CURRENT** - the number of the element is currently processed by the template

### Examples
-t list.template -e "Activity2" -o "query.out"

|Templates|Elements Tree|
|-------|----|
|![](images/list_template.png)![](images/elements_base_property_template.png)|![](images/project_browswer.png)|

_**Output**_
![](images/list_output.png)

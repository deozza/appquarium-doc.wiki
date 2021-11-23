# General good practices

## Naming convention

All functions, variables and comments must be written in english.

### Functions

* A function name is written in camel case. 
* The name must describe the action the function performs. 
* In the case of an Adapter function in the logic business, the function should be prefixed by the kind of action performed (`query` or `mutation` in the case of a GraphQL adapter for example)

### Variables

* A variable name is written in camel case
  * If it is easier to represent a variable from a data layer in snake case, it is permitted to do so
* The name must describe the purpose of the variable
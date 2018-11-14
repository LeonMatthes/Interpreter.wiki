# Block types
The ```type``` attribute of a **block object** may contain one of the following values:
* ```'Value'```
* ```'ParameterAccess'```
* ```'Function'```
* ```'VariableAccess'```
* ```'Return'```
* ```'If'```
* ```'While'```
* ```'VariableWrite'```
* ```'ExpressionStatement'```

## Expressions and statements
All types are split into two categories:
* Expression
    * ParameterAccess
    * Function
    * VariableAccess
* Statements
    * Return
    * If
    * While
    * VariableWrite
    * ExpressionStatement

Statements may contain Program-Flow-Ports as outputs, and contain exactly one Program-Flow-Port as input

## Additional attributes
According to the blocks type, the following additional attributes must be defined:
* Value
    * ```value```: The value of the Block, must be translatable into one of the **datatypes**
* Function
    * ```functionID```: A number, that must be either: a key to the ```functions``` attribute of the program, or the ID of a **primitive**, depending on the ```primitive``` attribute
    * ```primitive```: boolean, true if ```functionID``` refers to a primitive, false otherwise
* VariableAccess
    * ```variable```: must be a **variable identifier** of the current function
* VariableWrite
    * ```variable```: must be a **variable identifier** of the current function
* ExpressionStatement
    * ```expression```: must be a **block object** of an expression type

## Primitives
The available primitives can be received with a call to:
```javascript
Interpreter.primitives();
```
Example output:
``` javascript
[ { ID: 0,
    inputs: [ 'Double', 'Double' ],
    outputs: [ 'Double' ],
    name: '+' },
  { ID: 1,
    inputs: [ 'Double', 'Double' ],
    outputs: [ 'Double' ],
    name: '-' },
  { ID: 2,
    inputs: [ 'Double', 'Double' ],
    outputs: [ 'Double' ],
    name: '*' },
  { ID: 3,
    inputs: [ 'Double', 'Double' ],
    outputs: [ 'Double' ],
    name: '/' } ]
```
The output is an array of **primitive declarations**
Each **primitive declaration** has the following attributes:
* ```ID```: the ID of the primitive (see **Function blocks**)
* ```inputs```: an Array of **datatype names**
* ```outputs```: an Array of **datatype names**
* ```name```: a string containing the name of the function
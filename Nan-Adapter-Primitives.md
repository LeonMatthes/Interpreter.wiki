# Primitives
The available primitives can be read with a call to:
```javascript
Interpreter.primitives();
```
Example output:
``` javascript
[ { ID: 0,
    inputs: [ 'Double', 'Double' ],
    outputs: [ 'Double' ],
    name: '+',
    isStatement: false },
  { ID: 1,
    inputs: [ 'Double', 'Double' ],
    outputs: [ 'Double' ],
    name: '-',
    isStatement: false },
  { ID: 2,
    inputs: [ 'Double', 'Double' ],
    outputs: [ 'Double' ],
    name: '*',
    isStatement: false },
  { ID: 3,
    inputs: [ 'Double', 'Double' ],
    outputs: [ 'Double' ],
    name: '/',
    isStatement: false } ]
```
The output is an array of **primitive declarations**
Each **primitive declaration** has the following attributes:
* ```ID```: the ID of the primitive (see **Function blocks**)
* ```inputs```: an Array of **datatype names**
* ```outputs```: an Array of **datatype names**
* ```name```: a string containing the name of the function
* ```isStatement```: boolean, indicates whether this primitive should be a statement or an expression
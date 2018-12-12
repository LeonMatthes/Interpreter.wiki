# Primitives
The available primitives can be read with a call to:
```javascript
require('InterpreterNan').primitives();
```
Example output:
``` javascript
[ { ID: 0,
    inputs: [ 'Double', 'Double' ],
    outputs: [ 'Double' ],
    name: '+',
    blockType: 'Expression' },
  { ID: 1,
    inputs: [ 'Double', 'Double' ],
    outputs: [ 'Double' ],
    name: '-',
    blockType: 'Expression' },
  { ID: 2,
    inputs: [ 'Double', 'Double' ],
    outputs: [ 'Double' ],
    name: '*',
    blockType: 'Expression' },
  { ID: 3,
    inputs: [ 'Double', 'Double' ],
    outputs: [ 'Double' ],
    name: '/',
    blockType: 'Expression' } ]
```
The output is an array of **primitive declarations**
Each **primitive declaration** has the following attributes:
* ```ID```: the ID of the primitive (see **Function blocks**)
* ```inputs```: an Array of **datatype names**
* ```outputs```: an Array of **datatype names**
* ```name```: a string containing the name of the function
* ```blockType```: String, either "Expression" or "Statement"
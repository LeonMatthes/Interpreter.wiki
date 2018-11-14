# Specification of the Javascript bindings for the Interpreter

The Interpreter can be required in the following way:
```javascript
var Interpreter = require('InterpreterNan');
```

To create a new Program object and run it, use:
```javascript
var jsProgram = {/*This object contains the program definition*/};

var program = new Interpreter.Program(jsProgram);
program.run(1, 2, false); //The parameters to this function will be passed to the main function of the program
```

### Program objects
An object that may be parameter for an Interpreter.Program construction must have the following attributes:
* ```functions```: must contain a Map from Number to Function objects
* ```start```: must be a Number that is a valid key of the ```functions``` attribute

### Function objects
An object inside a program objects ```function``` attribute must be an object with the following attributes:
* inputs: An array of input *datatype names*
* outputs: An array of output *datatype names*
* variables: An array of variable declarations
* 
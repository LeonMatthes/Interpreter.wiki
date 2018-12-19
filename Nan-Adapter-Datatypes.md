# Datatypes
The list of available datatypes can be queried by calling:
```javascript
Interpreter.datatypes();
```
Example return value:
```javascript
[ { name: 'Boolean', casts: [ [Object] ] },
  { name: 'Double', casts: [ [Object] ] } ]
```

This will return an array of objects. Each of these objects has a ```name``` attribute and a ```casts``` attribute.
A **datatype name** must always be one of the names returned by this function.
The ```casts``` attribute is an Array which contains objects with the following attributes:
* ```target```: The datatype to cast to (always a **datatype name**)
* ```functionID```: The **[[primitive function ID|Nan-Adapter-Primitives]]** that converts the datatype to the ```target``` type
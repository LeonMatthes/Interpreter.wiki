# Type checking
The Interpreter has very strong type requirements, namely: there are no implicit conversions, the start and end **[[datatypes|Nan-Adapter-Datatypes]]** of a **connection** must always be the same!

Luckily the Interpreter can do the typechecking for you!
A typecheck is automatically invoked whenever you run a Program that you haven't typechecked before manually.
If such a Program is run and contains type-errors, a Javascript Exception will be thrown which contains a ```checkResult``` property, containing the **type check result**.

## Manual typechecking
If you want to manually typecheck a program to avoid errors when running the program, just call ```program.typeCheck()```.
The typeCheck-function will return a **type check result**, indicating whether the typecheck was successfull.

If you manually typecheck a program and then run it, the typecheck will not be performed again, but the execution will still fail with the same error as before.

## Type check results
A **type check result** is a javascript object which contains the following attributes:
- ```succeeded```: a boolean, indicating if the typecheck was successfull
- ```offenders```: an array containing objects with the following attributes:
    - ```functionID```: number, a **function identifier**, corresponds to the function inside the program that caused the typecheck to fail
    - ```blockIDs```: an array, containg **block identifiers**, corresponds to the blocks inside the function whose inputs caused the typecheck to fail
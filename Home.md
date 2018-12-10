Welcome to the OOP-Light wiki!
# - < W A R N I N G > -
Due to how preprocessor is implemented, you **can not** pass any argument to it which has a '**,**'!
For example, if you must pass [1, 2, 3] to SET_VAR macro, you must create a temporary variable first:
```
// The proper way to do it:
_var = [1, 2, 3];
SET_VAR(object, "dammage", _var);
// This will fail horribly:
SET_VAR(object, "dammage", [1, 2, 3]); // Don't do this!
```
I know this sucks, but what can I do? If you have any suggestions, let me know!
# Which macros do I use???
The set of provided macros is a bit chaotic, and it is not clear which are meant only for OOP_Light internal use and which are public, so here is a quick list of which macros you should use in your projects.
## Manipulating a variable of an object
You must specify the object, variable name as a string and a value.
Setting variable of an object:
```
// These two are equivalent
SET_VAR(object, variableName, value); // Long version
SETV(object, variableName, value); // Short version
// Example:
SETV(_myVeh, "dammage", 0); // Undammage the vehicle
```
Getting a variable value of an object:
```
GET_VAR(object, variableName);
GETV(object, variableName);
```
## Manipulating a static variable
You must specify class name as a string, variable name as a string and a value.
```
SET_STATIC_VAR(className, variableName, value);
SETSV(className, variableName, value);
GET_STATIC_VAR(className, variableName);
GETSV(className, variableName);
// Example:
SET_STATIC_VAR("vehicle", "numDammagedVehicles", 666);
```
## Calling a method
You must provide an object, a method name as a string and an array with extra parameters. If there are no parameters, provide an extra array.
```
CALL_METHOD(object, methodName, parametersArray);
CALLM(object, methodName, parametersArray);
// Example:
CALLM(_myVeh, "setDammage", [1]);
CALLM(_myVeh, "undammage", []); // Method doesn't need parameter, but you MUST pass an empty array anyway!
```
## Calling a method of specific class
Sometimes you might need to call a method of specific class, i.e. of your parent class.
```
CALL_CLASS_METHOD(classNameStr, objNameStr, methodNameStr, extraParams);
// Example:
CALL_CLASS_METHOD("vehicle", _myAirplane, "handleDammage", []);
```
## Calling a static method
You must provide class name as string, method name as string, and parameters just like above
```
CALL_STATIC_METHOD(classNameStr, methodNameStr, extraParams);
CALLSM(classNameStr, methodNameStr, extraParams);
// Example:
CALL_STATIC_METHOD("vehicle", "dammageAllVehicles", [1]);
```
## Creating/deleting objects
To create an object, you must specify class name and parameters of the constructor.
```
NEW(classNameStr, parametersArray);
DELETE(object);
// Example
_veh = NEW("vehicle", [getpos player]);
DELETE(_veh);
```
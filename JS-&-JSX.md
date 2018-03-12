https://www.smashingmagazine.com/2014/01/understanding-javascript-function-prototype-bind/


## 'this' in JS and React
* All functions have properties, when a function executes it gets the 'this' property.
* ^ 'this' property is a variable with the value of the object that invokes the function where 'this' is used
* ^ 'this' always refers to an object, the object that invokes the function that uses this
* When code is executed on browser all functions and variables are defined on 'window' object, so when this is used in a global function it refers to window.
* ^ Note that when we use strict mode, this holds the value of undefined in global functions and in anonymous functions that are not bound to any object.

## bind, apply, and call
1. Bind: creates a new function but has its 'this' property set to a particular object (so it sets this before it is called)

2. Call: calls a function with a given 'this' property and arguments.

3. Apply: calls a function with a given 'this' property and argument as an array.

* why is using an arrow function make it so we don't need to bind methods in the constructor in order to use as event handlers?
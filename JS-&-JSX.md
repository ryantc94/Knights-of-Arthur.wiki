https://www.smashingmagazine.com/2014/01/understanding-javascript-function-prototype-bind/

### JavaScript

## Functions
* All functions are objects, instances of Function and get their methods from Function.Prototype
* ^call, apply, bind
* > var f3 = function myName() {};
> f3.name
'myName'
... you can do this but I don't see how its useful



* Defining Function
1. Function expression: i.e var x = function() {}
* ^ when not given a name it is referred to as Anonymous Functions, vs when it is given a name and used for recursion.
2. Function declaration: i.e function x() {}
* ^ completely Hoisted
3. Function constructor: i.e new Function('x', 'y', 'return x+y') ... evaluates the strings as a function


* 3 ways to call a function
1. Normally
2. new x() -> function becomes a constructor and creates a new object
3. obj.x()

* Function Arity
* Extra args are ignored but can be retrieved through arguments object
* Missing args are set to undefined by default

* You can simulate Named Parameters by using an object literal {}

## ES6 Arrow Functions
* 

## 'this' in JS
* All functions have properties, when a function executes it gets the 'this' property.
* ^ 'this' property is a variable with the value of the object that invokes the function where 'this' is used
* ^ 'this' always refers to an object, the object that invokes the function that uses this
* When code is executed on browser all functions and variables are defined on 'window' object, so when this is used in a global function it refers to window.
* ^ Note that when we use strict mode, this holds the value of undefined in global functions and in anonymous functions that are not bound to any object.

## bind, apply, and call
1. Bind: creates a new function but has its 'this' property set to a particular object (so it sets this before it is called)

2. Call: calls a function with a given 'this' property and arguments.

3. Apply: calls a function with a given 'this' property and argument as an array.

* why is using an arrow function make it so we don't need to bind methods in the constructor in order to use as event handlers (react question)?

## map, reduce, filter
1. Map

2. Reduce

3. Filter

***

### JSX
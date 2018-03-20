https://www.smashingmagazine.com/2014/01/understanding-javascript-function-prototype-bind/

## JavaScript

### JS Expression vs. Statement
* JS Expressions: Expressions produce values. They are function arguments, the right side of an assignment, etc
```javascript
3 * 7
```
* JS Statements: Statements “do things.” A program is a sequence of statements. Here is an example of a statement, which declares (creates) a variable foo
```javascript
var foo;
```

### Functions
* All functions are objects, instances of Function and get their methods from Function.Prototype
* ^call, apply, bind
> var f3 = function myName() {};
  f3.name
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

### Objects and Inheritance
http://speakingjs.com/es5/ch17.html#prototype_relationship

* A key/value entry in an object is referred to as a _**property**_, where the key can only be a string but the value can be anything.

3 types of Property
1. Properties: mapping from string to value.
2. Accessors: accessors allow you to compute the values of properties i.e Getter Setter
3. Internal Properties

#### Object Literals
* Allows you to create direct instances of Object.
* 'Dot Operator' allows you to get and set properties from objects as well as call methods.

```javascript
const obj = {
   x: "x",
   func: function(){}
}

obj.x //get
obj.func() //method
obj.y = 1 //sets y and if y doesn't exists adds y
delete obj.y //removes y from obj, it returns false if cannot be done and true if can
```
* 'Bracket Operator' allows you to get access properties via expressions and keys that are not identifiers.

### 'this'
* All functions have properties, when a function executes it gets the 'this' property.
##### Methods
* ^ 'this' property is a variable with the value of the object that invokes the method where 'this' is used
* ^ 'this' always refers to an object, the object that invokes the method that uses this
##### Function
* When code is executed on browser all functions and variables are defined on 'window' object, so when this is used in a global function it refers to window.
* ^ When we use strict mode, this holds the value of undefined in global functions and in anonymous functions that are not bound to any object.
* In terms of Methods, 'this' always refers to the object calling the method.
* When methods are called without the dot operator, as function calls the 'this' context becomes global as it does when its a function.
* Functions are object so they also have methods... as the following
1. **Bind**: creates a new function but has its 'this' property set to a particular object (so it sets this before it is called)
2. **Call**: calls a function with a given 'this' property and arguments.
3. **Apply**: calls a function with a given 'this' property and argument as an array.
* why is using an arrow function make it so we don't need to bind methods in the constructor in order to use as event handlers (react question)?
* ... theres more info on this 

#### Inheritance (Prototype Based)
* Every object can have another object as its prototype, and inherits all its prototype's properties (inherits them from the X.prototype property)
![](http://speakingjs.com/es5/images/spjs_2101.png)
* An object can specify its prototype by the internal [[Prototype]] property, however this is not something we can touch.
* Instead you can use Object.create(prototype, object).
```javascript
var PersonProto = {
    describe: function () {
        return 'Person named '+this.name;
    }
};
var jane = Object.create(PersonProto, {
    name: { value: 'Jane', writable: true }
});

//Or you can do ...
var jane = Object.create(PersonProto);
jane.name = 'Jane';
```
* Another way is to use __proto__, however this is not supported in ECMA5.
* When you access a property on an object, it'll first look for it in the object and if not found will climb the prototype ladder all the way up to Object.prototype. However, Setting & Deleting don't climb it affects only its own properties.
* A method is _**overridden**_ in the chain if an earlier object has the method.
* Object.getPrototypeOf(obj)
* Object.isPrototypeOf(obj)

* Listing keys:
```javascript
// 1. All Properties
for («variable» in «object»)
    «statement»

// 2. Own Properties
Object.getOwnPropertyNames(obj)

// 3. Own Properties & Enumerable
Object.keys(obj)

// 4. Checks if property exists
propKey in obj

// 5. Checks if property exists
Object.prototype.hasOwnProperty(propKey)
```

#### Accessors
```javascript
var obj = {
    get foo() {
        return 'getter';
    },
    set foo(value) {
        console.log('setter: '+value);
    }
};
```
#### Property Attribute and Property Descriptor
* A properties state (data and metadata) are stored in its _**attribute**_.
* Attribute keys are usually written within [[]].
* Attributes specific to properties are [[Value]] <- default undefined its data & [[Writable]] <- default false (is it modifiable).
* Accessors [[Set]] <- default undefined [[Get]] <- default undefined
* All properties have attributes [[Enumerable]] <- default false & [[Configurable]] <- default false (controls the writability of a property’s metadata)
* _**Property Descriptors**_ is a way to work with attributes, and are used for 2 kinds of operations
1. Getting Descriptors: all attributes of a property are returned as decriptors
2. Defining a Property: _**Object.defineProperty()**_
```javascript
// Uses default values
var obj = {};
Object.defineProperty(obj, 'foo', { configurable: true });
Object.getOwnPropertyDescriptor(obj, 'foo')
{ value: undefined,
  writable: false,
  enumerable: false,
  configurable: true 

// Doesn't change attributes that are not specified
Object.defineProperty(obj, 'foo', { writable: true });
Object.getOwnPropertyDescriptor(obj, 'foo')
{ value: undefined,
  writable: true,
  enumerable: false,
  configurable: true }

// Object.getOwnPropertyDescriptor(obj, propKey)
// Object.defineProperty(obj, propKey, propDesc)
// Object.defineProperties(obj, propDescObj) <- The batch version of Object.defineProperty()
// Object.create(proto, propDescObj?)
```
* To copy an object it must:
1. The copy must have the same prototype (see Layer 2: The Prototype Relationship Between Objects) as the original.
2. The copy must have the same properties, with the same attributes as the original.

* Defining vs Assigning (=):
> Defining a property means creating a new own property or updating the attributes of an existing own property. In both cases, the prototype chain is completely ignored.
Assigning to a property prop means changing an existing property. If the property is not-writable then assigning won't work and will throw error in strict mode.
* Enumerability
> The only operations affected by enumerability are:
The for-in loop
Object.keys() (Listing Own Property Keys)
JSON.stringify() (JSON.stringify(value, replacer?, space?))

#### Protecting an Object
1. Preventing Extensions: 
```javascript
Object.preventExtensions(obj) //prevents object from being added to but properties can still be deleted
Object.isExtensible(obj) //checks
```
2. Sealing: 
```javascript
Object.seal(obj) // prevents extensions and unconfigurable (attributes can't be changed)
Object.isSealed(obj) //checks
```
3. Freezing:
```javascript
Object.freeze(obj) //all properties are ready only and sealed
```
* Protection is shallow since properties with mutable object can still be changed as well as the objects prototype.

### Constructors - Factories for Instances
* http://reactkungfu.com/2015/07/why-and-how-to-bind-methods-in-your-react-component-classes/
> Functions designed to be used with 'new' syntax are called _**constructors**_, a function called with new will have this context pointing to empty object and and will return this by default.
* Constructors create objects that are called _**instances**_, and is invoked using the 'new' operator.
> 
1. Data is instance-specific and stored in the own properties of the instance objects.
2. Behavior is shared by all instances—they have a common prototype object with methods.
* 'new' operator create a new object with the proptype of the Object and sets up data (...)
* For example:
![](http://speakingjs.com/es5/images/spjs_2103.png)

* **Terminology of Prototype**
1. Prototype Definition 1 (prototype relationship): An object can be the prototype of another object
2. Prototype Definition 2 (prototype property): Each constructor C has a prototype property that refers to an object. That object becomes the prototype of all instances of C.
* Because of ambiguity Prototype Definition 2 can be also called instance prototype.

* By default constructor C will have prototype of C.prototype which will in turn have constructor of C.
* instanceOf: determines whether value has been created by the constructor Constr or a subconstructor.
```javascript
value instanceof Constr
```
* null's prototype if not Object.prototype

* es6 object shorthand instantiating... (functional components)

### ES6 Arrow Functions
* 

### ES6 Classes JS (this is built of Prototyping the Objects and Inheritance section)
https://medium.com/@dan_abramov/how-to-use-classes-and-sleep-at-night-9af8de78ccb4
https://medium.freecodecamp.org/elegant-patterns-in-modern-javascript-ice-factory-4161859a0eee
* Classes are not hoisted

#### 2 ways to define a class
1. Class expression: 
```javascript
                    //[this name is optional]
const MyClass = class mine{};```
2. Class declaration: 
```javascript
class MyClass {}
```
#### Class Body
* Can only contain methods, not data
* 3 types of methods
```javascript
class foo {
// 1. The constructor: defines the function that represents the class
    constructor(){}
// 2. Static: static properties (or class properties) are properties of the class itself, Static method calls are made directly on the class and are not callable on instances of the class.
    static staticMethod(){}
// 3. Prototype method: are properties of the class prototype and are usually methods and inherited by instances of the class
    protoTypeMethod(){}
    // some method names can be special like iterable (look it up) also look up generator methods
    ['dynamicName'](){}
// 4. get and set methods
    get getter(){}
    set setter(value){}
}
```
* Static data properties are not supported yet, so instead you can do it by putting the data on 'this'
```javascript
class Point {
    constructor(x, y) {
        //In a constructor function this does not have a value. It is a substitute for the new object. The value of 'this' will become the new object when a new object is created.        
        this.x = x;
        this.y = y;
    }
}
Point.ZERO = new Point(0, 0);

//or a static getter
class Point {
    constructor(x, y) {
        this.x = x;
        this.y = y;
    }
    static get ZERO() {
        return new Point(0, 0);
    }
}
```

#### Methods within Constructors
*

#### Subclassing
* 'extends' keyword lets you create a subclass of an existing constructor
* Base class: is a class without extends (like a parent class)
* Derived class: is a class with extends

* '_**super**_' can be used in 2 ways:
1. in a constructor to make the super-constructor call
2. inside method definitions in order to reference super-properties
* Static methods are inherited and can be called with super
* In a derived class super() must come before this in a constructor and the constructor must have a super()

* http://exploringjs.com/es6/ch_classes.html#_overriding-the-result-of-a-constructor (i dont see the use case for this)

* If you don't specify a constructor, then in a non derived class the constructor will be empty and in a derived class the constructor will grabs super args

* In es6 you can now subclass build-in classes, such as Error, Array, ...etc

#### Private Data in Classes

* To Be Continued...  

### map, reduce, filter (Array Methods)
1. **Map**: returns a new array with the results of applying a callback to each element in original array 
2. **Reduce**: applies a callback on an accumulator and each element in array and returns single value, the accumulator should be in callback parameters i.e (accumulator, nextElement)
* ^If no initial value is supplied, the first element in the array will be used^
3. **Filter**: returns a new array with the elements in the original array that pass the callback

### Callback Functions + Async
* While the execution of JavaScript is blocking (is single-threaded), I/O operations are not.
* Callbacks are asynchronous, look at setTimeout inside functions as an example, callbacks will wait to be fired until a response is received.
* ^ Node, for example, is built entirely on an asynchronous concept and uses callbacks extensively.

https://brandonwamboldt.ca/asynchronous-javascript-with-callbacks-1769/
https://medium.com/codebuddies/getting-to-know-asynchronous-javascript-callbacks-promises-and-async-await-17e0673281ee


### Promises

### Async Await

***

## JSX

* You can embed any JavaScript _expression_ in JSX by wrapping it in curly braces {}.
* "" and {js} can be used for attributes
* JSX can be line separated, however when doing this, it is recommended to wrap it in parentheses to avoid the pitfalls of automatic semicolon insertion.

### JSX Under the Hood
* JSX evaluates to JS objects (which is why it can be stored as a JS variable)
* JSX is compiled down to React.CreateElement()
* Basically React.CreateElement creates code like this (this is why you need to import React when using JSX)

```javascript
//JSX           [JSX Part ..............]
const element = <div name="hi"> hi </div>

//React.CreateElement [children will be null if no children]
const element = React.CreateElement("hi", {className:"hi"} ,"hi")

//Output of Both (React Element)
const element = {type: 'h1', props: {className: "hi", children: "hi"}};
```

* When a JSX tag is capitalized it indicates that it is a React Component i.e <Component />
* ^ That is why components must be capitalized
* JSX tag also recognizes dot notation i.e <Component.Child />, but not bracket notation i.e <Component[x]> (it doesn't recognize JS expressions)

### Props in JSX
* Props default to true if not given a value i.e the require in forms
* Props can be passed as a spread operator and de-structuring can prevent certain props from being passed
```javascript
const props = {}
const element = <Component {...props} />

const props = {x, ...other}
const element = <Component {...other} />
```
### JSX Children

* Content between JSX opening and closing tags is placed in special props: 'props.children'
_This special children props can be used as a pattern for React to not have to pass a bunch of props through a parent to get to a child_
* JSX removes white space
* {} allows JS expressions to be JSX children as well so you can do stuff like this
```javascript
function Item(props) {
  return <li>{props.message}</li>;
}

function TodoList() {
  const todos = ['finish doc', 'submit pr', 'nag dan to review'];
  return (
    <ul>
      {todos.map((message) => <Item key={message} message={message} />)}
    </ul>
  );
}
```
* JSX can take calls backs such as for handling events (well a callback is just a function expression so... kinda reasonable)
* {true}, {false}, {undefined}, and {null} are not rendered but falsey values such as '0' are, so make sure in conditional rendering to convert to boolean, and if you want the actual word to make it a String()

* React render can also return an array of elements (???)

* JSX Prevents Injection Attacks ... huh look into this
* HTML unescaped?
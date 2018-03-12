## React Development

* Remember React is a JavaScript library, on the low-level I think its just creating the DOM by adding to the document.() ...
* TODO: Should read about the virtual DOM and take notes...
* 'index.js is the standard way to mount a React application into the DOM.' - Link 3

* What’s the difference between client side rendering and server side rendering?
* ^ Client side rendering — Normally when using React, your browser will download a minimal HTML page, and the content will be filled in by JavaScript.
* ^ With Server side rendering, the initial content is generated on the server, so your browser can download a page with HTML content already in place. Updates to the content are still handled in the browser.

### Serving React Server Side (Link 3)
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals
* http://wesbos.com/template-strings-html/
* ... I did not know you could just write HTML into a constant and then just give that to the DOM in the html property with javascript.
* This relies on webpack to compile (static?) files
* https://reactjs.org/docs/react-dom-server.html#rendertostring

### Serving React Client Side
* Look at Create-React-App I think it scaffolds a client side react app by default

### Virtual DOM
* https://hackernoon.com/virtual-dom-in-reactjs-43a3fdb1d130
* Basically React keeps a DOM object called the Virtual DOM and a version of the previous snapshot of the Virtual DOM. Once a change is made React will batch the changes, and revise the DOM only at the point it was changed with the batch of modifications.

***

## React Coding

### Forms in React
* https://goshakkk.name/instant-form-fields-validation-react/
* https://goshakkk.name/controlled-vs-uncontrolled-inputs-react/

### Lifting State in React
* Very similar to how you make inputs controlled/uncontrolled.
* You pass a function to a component through props. The component will call that function when needed, and the function in the parent setState of this. Also needs bind... so look into that...

### 'this' in React
* https://medium.freecodecamp.org/react-binding-patterns-5-approaches-for-handling-this-92c651b5af56

***

## Webpack 

1. Entry
* Specify entry with 'entry:' property
* From entry it outputs dependencies into 'bundles'

2. Output
* Specify output with 'output:' property
* Tells webpack where to output 'bundles' and what to name them

3. Loader
* 

4. Plugin



***

## Create-React-App

* react-script is the engine that starts react.
* is webpack in the only way to run a react server and test for development?...
* ^ check webpack-dev-server

## React-Router

#### React Router is dynamic Routing
* Dynamic Routing vs Static Routing
* ^ Link 2 (Look at the second answer, the first answer touches upon a different point about React-Router and not about Dynamic Routing (kinda but not really, more like dynamically creating React-Router routes)...
* ^ Dynamic Routing: Routes are determined after render and know which component to render
* ^ Static Routing: Routes are defined in server before render
* https://github.com/ReactTraining/history

#### BrowseRouter

#### Link to=[{object}|'string'] replace=bool innerRef={function} attributes
* ^ to: can be a string for the new location or an object with {pathName, search, hash, state}
* ^ replace: replaces previous item on history stack
* ^ innerRef: callback?
* can pass attributes

#### NavLink

#### Redirect

#### Route path='string' exact=bool strict=bool sensitive=bool component|render|children
* ^Renders a component when a <Location> matches a <Route> path

#### Location
* ^ The router will provide you with a location object in a few places:
Route component as this.props.location
Route render as ({ location }) => ()
Route children as ({ location }) => ()
withRouter as this.props.location

## Links
***
1. https://github.com/facebook/react/issues/9681
2. https://stackoverflow.com/questions/46096518/what-exactly-is-dynamic-routing-in-reactjs
3. https://medium.com/styled-components/the-simple-guide-to-server-side-rendering-react-with-styled-components-d31c6b2b8fbf
4. https://www.fullstackreact.com/30-days-of-react/
5. https://www.fullstackreact.com/p/using-webpack-with-create-react-app/
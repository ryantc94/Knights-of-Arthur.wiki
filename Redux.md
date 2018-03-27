
## Core Concepts
https://developer.apple.com/library/content/documentation/General/Conceptual/DevPedia-CocoaCore/ModelObject.html
* Actions are objects that describe changes to state
* Reducers are functions that take state and actions and return next state, with one main reducer that returns entire new state

## Three Principles
* Store contains all state
* State is read-only and can only be changed by dispatching action
* Reducers have to be pure functions

## Actions
**Actions**: data payloads that send information from application to the store, and are the only information stores can receive.
* store.dispatch(), dispatches an action to update the store
* Actions are plain javaScript objects, and they must have a property 'type'
```javascript
{
  //'type' is required
  type: 'example_action',
  text: 'This action is an example'
}
```
### Action Creators
* **Action Creators** are functions that create actions.
```javascript
function actionCreator(text) {
  return {
    type: 'example_action',
    text
}
```
* Action creator dispatch (why cant dispatch be in the action creator and has to be given to dispatch)???

## Reducers
**Reducers**: specifies how the state changes in response to dispatched action.

## Store

## Data Flow

## Redux + React
https://github.com/reactjs/react-redux

## Async Actions

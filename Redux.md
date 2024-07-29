# Redux
Redux is a predictable state container for JavaScript applications, commonly used with libraries like React. It helps you write applications that behave consistently, run in different environments (client, server, and native), and are easy to test. Redux is primarily used for managing the state of an application, making it easier to track changes and debug issues.

## Core Concepts of Redux  

* Store: The state of the entire application is stored in a single JavaScript object called the store.
* Actions: Actions are plain JavaScript objects that describe what happened in the application. Each action must have a type property and can have additional data.
* Reducers: Reducers are pure functions that take the current state and an action as arguments and return a new state.
* Dispatch: Dispatch is a method used to send actions to the store. When an action is dispatched, the store runs the reducer and updates the state.
* Selectors: Selectors are functions that extract and return specific parts of the state from the store.

## How Redux Works

1. Dispatching Actions: When something happens in the application (like a user click), an action is dispatched to the store. Actions can have payload.
1. Reducers: The store runs the reducer with the current state and the dispatched action. The reducer determines how the state should change.
1. Updating State: The store updates the state based on the result of the reducer.
1. Subscribing to Changes: Any components or functions that need to know about the state change are notified.

```
  +---------------------------+
  |                           |
  |      User Interface       |
  |                           |
  +------------|--------------+
               |
               | (1) User interacts with the UI
               |
  +------------v--------------+
  |                           |
  |         Action            |
  |                           |
  +------------|--------------+
               |
               | (2) Action is dispatched
               |
  +------------v--------------+
  |                           |
  |         Store             |
  |                           |
  +------------|--------------+
               |
               | (3) Store forwards action to reducer
               |
  +------------v--------------+
  |                           |
  |         Reducer           |
  |                           |
  +------------|--------------+
               |
               | (4) Reducer processes action and updates state
               |
  +------------v--------------+
  |                           |
  |         State             |
  |                           |
  +------------|--------------+
               |
               | (5) Store updates state
               |
  +------------v--------------+
  |                           |
  |      User Interface       |
  |                           |
  +---------------------------+

```



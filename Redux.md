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
Let us understand this with a simple Counter application using React and Redux.

1. First, create a new React project and install Redux and React-Redux:

```bash
npx create-react-app redux-counter`
cd redux-counter`
npm install redux react-redux`
```
2. Create Redux Store, Actions, and Reducers

Create the action.js file: 

Here we are defining two actions 'Increment' and 'Decrement'

```js
// src/actions.js

export const increment = () => ({
  type: 'INCREMENT',
});

export const decrement = () => ({
  type: 'DECREMENT',
});
```
Create the reducers: 

```js
// src/reducer.js

const initialState = {
  count: 0,
};

const counterReducer = (state = initialState, action) => {
  switch (action.type) {
    case 'INCREMENT':
      return {
        ...state,
        count: state.count + 1,
      };
    case 'DECREMENT':
      return {
        ...state,
        count: state.count - 1,
      };
    default:
      return state;
  }
};

export default counterReducer;
```
Note : In Redux, state is immutable. This means you should not directly modify the existing state object. Instead, you create a new state object with the desired changes. Using the spread operator to copy the existing state and then specifying changes ensures that the original state remains unchanged.

The spread operator (...) is used to create a shallow copy of the existing state object. In this case, ...state means "copy all properties from the current state into the new state object."   
count: state.count + 1 updates the count property of the new state object.  

Create the Store :  

```js
// src/store.js

import { createStore } from 'redux';
import counterReducer from './reducer';

const store = createStore(counterReducer);

export default store;

```

3. Connect Redux to React

```js
// src/index.js

import React from 'react';
import ReactDOM from 'react-dom';
import { Provider } from 'react-redux';
import App from './App';
import store from './store';

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
);

```
4. Create React Components  
Create the Counter.js component : 

```js
// src/Counter.js

import React from 'react';
import { useSelector, useDispatch } from 'react-redux';
import { increment, decrement } from './actions';

const Counter = () => {
  const count = useSelector((state) => state.count);
  const dispatch = useDispatch();

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={() => dispatch(increment())}>Increment</button>
      <button onClick={() => dispatch(decrement())}>Decrement</button>
    </div>
  );
};

export default Counter;

```
Modify the App.js file:

```js
// src/App.js

import React from 'react';
import Counter from './Counter';

const App = () => (
  <div>
    <h1>Redux Counter</h1>
    <Counter />
  </div>
);

export default App;

```
### Summary   

1. Store: Created in store.js, holds the state of the application.
2. Actions: Defined in actions.js, describe what should be done (increment or decrement).
3. Reducer: Defined in reducer.js, specifies how the state changes in response to actions.
4. Provider: Wraps the app in index.js, making the Redux store available to all components.
5. useSelector: Hook used in Counter.js to access the state from the store.
6. useDispatch: Hook used in Counter.js to dispatch actions to the store.

## Using Redux toolkit 
Redux Toolkit simplifies the setup and usage of Redux by providing helper functions and conventions.  

1. First, create a new React project and install Redux Toolkit and React-Redux:  

```bash
npx create-react-app redux-toolkit-counter
cd redux-toolkit-counter
npm install @reduxjs/toolkit react-redux

```  
2. Create the counterSlice.js file:  

The CreateSlice is part of redux toolkit that simplifies Redux implementation. This function is used to create a slice of the Redux state. It **automatically **generates action creators and action types that correspond to the reducers and state.

```js
// src/features/counter/counterSlice.js

import { createSlice } from '@reduxjs/toolkit';

const initialState = {
  count: 0,
};

const counterSlice = createSlice({
  name: 'counter',
  initialState,
  reducers: {
    increment: (state) => {
      state.count += 1;
    },
    decrement: (state) => {
      state.count -= 1;
    },
    incrementByAmount: (state, action) => {
      state.count += action.payload;
    },
  },
});

export const { increment, decrement, incrementByAmount } = counterSlice.actions; // automatically generate actions 
export default counterSlice.reducer; 

```

* createSlice: This function is used to create a slice of the Redux state. It automatically generates action creators and action types that correspond to the reducers and state.

* name: This is the name of the slice. In this case, it's 'counter'.

* initialState: This is the initial state of the slice. It should be defined before this code snippet. For example, it might look like const initialState = { count: 0 };.

* reducers: This is an object where you define the reducer functions. Each function takes the current state and an action as arguments and returns the new state.

* increment: This reducer increases the count property of the state by 1.
* decrement: This reducer decreases the count property of the state by 1.
* incrementByAmount: This reducer increases the count property of the state by the amount specified in action.payload.

3. Configure the store 
```js
// src/app/store.js

import { configureStore } from '@reduxjs/toolkit';
import counterReducer from '../features/counter/counterSlice';

const store = configureStore({
  reducer: {
    counter: counterReducer,
  },
});

export default store;
```
4. Connect Redux to React  

```js
// src/index.js

import React from 'react';
import ReactDOM from 'react-dom';
import { Provider } from 'react-redux';
import App from './App';
import store from './app/store';

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
);
```  
5. Create React Components  

```js
// src/features/counter/Counter.js

import React, { useState } from 'react';
import { useSelector, useDispatch } from 'react-redux';
import { increment, decrement, incrementByAmount } from './counterSlice';

const Counter = () => {
  const count = useSelector((state) => state.counter.count);
  const dispatch = useDispatch();
  const [incrementAmount, setIncrementAmount] = useState('2');

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={() => dispatch(increment())}>Increment</button>
      <button onClick={() => dispatch(decrement())}>Decrement</button>
      <input
        type="number"
        value={incrementAmount}
        onChange={(e) => setIncrementAmount(e.target.value)}
      />
      <button onClick={() => dispatch(incrementByAmount(Number(incrementAmount) || 0))}>
        Increment by Amount
      </button>
    </div>
  );
};

export default Counter;
```
Modify App.js 

```js
// src/App.js

import React from 'react';
import Counter from './features/counter/Counter';

const App = () => (
  <div>
    <h1>Redux Toolkit Counter</h1>
    <Counter />
  </div>
);

export default App;
```
### Explanation  

* counterSlice.js: This file uses createSlice from Redux Toolkit to create a slice of the Redux state. The slice includes the initial state, the reducer functions, and the action creators.
* store.js: Configures the Redux store using configureStore from Redux Toolkit, which automatically sets up the Redux DevTools extension and other middleware.
* Counter.js: The component uses useSelector to access the Redux state and useDispatch to dispatch actions. It includes an input field to dispatch an action with a payload.

### Summary of Changes  

* Redux Toolkit: Simplifies creating actions and reducers with createSlice.
* Payloads: Added the incrementByAmount action to handle payloads.
* Simplified Store Configuration: Used configureStore from Redux Toolkit.
* This example demonstrates how Redux Toolkit can simplify Redux usage while maintaining the ability to dispatch actions with payloads.





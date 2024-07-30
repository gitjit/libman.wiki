Setting up React Project 

```sh
//inside lib-man folder
$ npm create vite@latest lib-app
$ cd lib-app
$ npm i
$ npm run dev
```

After cleaning up the boilerplate, we will set up some basic style CSS for our app in index.css. Please refer to index.css.
Let us start by creating the Home Page component. All components are paged and grouped under pages folder in src. 

## Home Page
Let us start with Home, where we must show the Login Form based on whether the user signed in. So go to pages\HomePage and create the component as shown below.
```ts
interface HomePageProps {
   user:User | undefined
   onUserLoggedIn : (user:User)=>void
}

const HomePage: React.FC<HomePageProps> = ({ user, onUserLoggedIn}) => {
  return (
    <div className='page'>
      Home 
      {
        user ? <p>{user.email}</p>:<LoginForm onUserLoggedIn={onUserLoggedIn}/>
      }
    </div>
  );
};

export default HomePage;
```
Now let us create our Login Form as shown below. 

```ts
import React, { MouseEventHandler, useRef, useState } from 'react';
import axios from 'axios';
import User from '../../../models/User';
import "./LoginForm.css"

interface LoginFormProps {
  onUserLoggedIn : (user:User) => void;
}

const LoginForm: React.FC<LoginFormProps> = ({onUserLoggedIn}) => {
    const [error,setError] = useState(Boolean)
    const emailRef = useRef<HTMLInputElement>();
    const passwordRef = useRef<HTMLInputElement>();
    const apiUrl = "http://localhost:8000/auth/login";

    const handleLoginUser:MouseEventHandler<HTMLButtonElement> = async(e) => {
        e.preventDefault();
        if(emailRef.current && passwordRef.current){
          try {
            const response = await axios.post(apiUrl,{email:emailRef.current.value, password:passwordRef.current.value});
            console.log('Login successful:', response.data);
            onUserLoggedIn(response.data);
          } catch (error:any) {
            console.log("There was an error logging in :", error);
            setError(error);
          }
        }
    }


    return (
        <form className="login-form">
          <h2>Please Login</h2>
          {error ? <p className="login-form-error">Username or password incorrect</p> : <></>}
          <div className="login-form-input-group">
            <h6>Email</h6>
            <input className="login-form-input" placeholder='email' name='email' required ref={emailRef} />
          </div>
          <div className="login-form-input-group">
            <h6>Password</h6>
            <input className="login-form-input" placeholder='password' name='password' type='password' required ref={passwordRef} />
          </div>
          <button className="login-form-submit" onClick={handleLoginUser}>Login</button>
          <p>
            Don't have an account?
            <span className="login-form-register">Create one here.</span>
          </p>
        </form>
      );
      
};

export default LoginForm;
```
The logic is to try to sign-in using axios post and if success call the onUserLoggedIn (which is part of prop) to send the logged in user detail back to Home page and back to the App. 

```ts
import { useState } from "react"
import HomePage from "./pages/HomePage/HomePage"
import User from "./models/User";

function App() {
  
  const [user ,setUser] = useState<User>();

  const onUserLoggedIn = (user:User) => {
    setUser(user)
  }

  return (
    <div>
      <HomePage user={user} onUserLoggedIn={onUserLoggedIn} />
    </div>
  )
}

export default App
```
As we have seen we are using prop drilling and its hard to manage for bigger project. So let us move to Redux state management.

## Redux state management  

```bash
npm i redux react-redux @reduxjs/toolkit
```






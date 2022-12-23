**Describe the main concepts of React**
* **React is a lib, not a framework:** Angular or Ember are frameworks where some decisions are already made for you. It means that you need to **extend** the framework to build your own application. React is just a library and you need to make all decisions by yourself. A lib is a set of functions that you **import** to create new applications. The React lib focuses on helping you to build user interfaces using components.

* **JSX (JavaScript XML):** JSX allows us to write HTML in React components. JSX makes it easier to write and add HTML in React.

We can create React elements without JSX, but it'd look like this:
```javascript
const myElement = React.createElement('h1', {}, 'I do not use JSX!');

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(myElement);
```

Instead, we can use JSX to make it cleaner:
```javascript
const myElement = <h1>I Love JSX!</h1>;

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(myElement);
```
As you can see in the last example, JSX allows us to write HTML directly within the JavaScript code.
JSX is an extension of the JavaScript language based on ES6, and is translated into regular JavaScript at runtime.

* **Virtual DOM:** React keeps a lightweight representation of the real DOM in the memory, and that is known as the virtual DOM. When the state of an object changes, virtual DOM changes only that object in the real DOM, rather than updating all the objects.

* **Components:**



**What is a prop in React?**

**How do you manage state in React?**

**Describe the differences between functional and class components.**

**In what situation would you apply `useEffect` hook?**

**How can you share a value in different components without using props?**
Context

 
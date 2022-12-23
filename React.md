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

Web browsers cannot read JSX directly. This is because they are built to only read regular JS objects and JSX is not a regular JavaScript object. For a web browser to read a JSX file, the file needs to be transformed into a regular JavaScript object. For this, we use **Babel**.

* **Virtual DOM (Document Object Model):** The DOM represents an HTML document with a logical tree structure. Each branch of the tree ends in a node, and each node contains objects. React keeps a lightweight representation of the real DOM in the memory, and that is known as the virtual DOM. When the state of an object changes, virtual DOM changes only that object in the real DOM, rather than updating all the objects.

* **Components:** are the building blocks of any React application, and a single app usually consists of multiple components. It splits the user interface into independent, reusable parts that can be processed separately.

A **Class** component must include the extends `React.Component` statement. This statement creates an inheritance to React.Component, and gives your component access to `React.Component` functions.

The component also requires a `render()` method, this method returns HTML.

```javascript
class Car extends React.Component {
  render() {
    return <h2>Hi, I am a Car!</h2>;
  }
}
```

A **Function** component also returns HTML, and behaves much the same way as a Class component, but Function components can be written using much less code, are easier to understand.

```javascript
function Car() {
  return <h2>Hi, I am a Car!</h2>;
}
```


**What is a prop in React?**

**How do you manage state in React?**

The state is a built-in React object that is used to contain data or information about the component. The state in a component can change over time, and whenever it changes, the component re-renders.

The change in state can happen as a response to user action or system-generated events. It determines the behavior of the component and how it will render.

Example?

**Describe the differences between functional and class components.**

**In what situation would you apply `useEffect` hook?**

**How can you share a value in different components without using props?**
Context

 
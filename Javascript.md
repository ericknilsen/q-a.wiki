**How does Event Loop work in Javascript?**

The Event Loop has one simple job - to monitor the **Call Stack** and the **Event Queue**. The Call Stack is a mechanism for an interpreter (like the JS interpreter in the browser) to keep track of the functions called in a script. The Event Queue is responsible for sending new functions to the Call Stack for processing. If the Call Stack is empty, it will take the first event from the queue and will push it to the Call Stack, which effectively runs it.
Such an iteration is called a tick in the Event Loop. Each event is just a function callback.

Javascript processes events in a synchronous way from an event queue (FIFO): 
```javascript
while (queue.waitForMessage()) { 
   queue.processNextMessage(); 
}
```

Take a look at this code:
```javascript
console.log('Hi');
setTimeout(function cb1() { 
    console.log('cb1');
}, 5000);
console.log('Bye');
```

![Event Loop](https://miro.medium.com/max/700/1*TozSrkk92l8ho6d8JxqF_w.gif)


The functions are placed in the Call Stack in the same order as defined in the script file. Because `cb1()` is a callback function and it's passed as a param to an async caller (`setTimeout`), `cb1()` is registered as an event in the Event Queue. Once the callback is returned, the Event Queue places `cb1()` in the Call Stack to be executed.

[Reference](https://blog.sessionstack.com/how-javascript-works-event-loop-and-the-rise-of-async-programming-5-ways-to-better-coding-with-2f077c4438b5)



**What are the differences between Callbacks and Promises? How Promises solve the callback hell problem?**

In a simple way, a Callback is a function passed as an argument to another function:
```javascript
function myDisplayer(some) {
   document.getElementById("demo").innerHTML = some;
}

function myCalculator(num1, num2, myCallback) {
   let sum = num1 + num2;
   myCallback(sum);
}

myCalculator(5, 5, myDisplayer);
```

JavaScript is a single-threaded concurrent language. It has a single call stack. Whenever an event is fired it gets queued up in the Message Queue. Event Loop checks keep on checking if there is an event present in the Queue - it processes it and removes the event from the queue. So as long as there are events in the Queue, the event loop is active.

What happens when a few events are in the Queue already? The event gets lined up waiting for its turn. But how does the piece of code knows that the event has been processed at a point in time? Now here comes the concept of Callbacks. You don't just queue the event in Message Queue but also a function that gets called when the event has been processed. This function is called a callback.

Suppose we want to calculate a sequence of sums after two seconds, using the result of the current sum as the paremater of the next. The call to _calculateSumAfter2Sec_ function below is assyncronous by definition:
```javascript
function calculateSumAfter2Sec(a, b) {
  setTimeout(function () {
    return a + b;
  }, 2000);
}

function call() {
  const r1 = calculateSumAfter2Sec(1, 2);
  const r2 = calculateSumAfter2Sec(3, r1);
  const r3 = calculateSumAfter2Sec(4, r2);
  console.log("calculateSumAfter2Sec sum is: " + r3); //undefined
}

call();
```
_r3_ is undefined because when _console.log_ is called, _r1_ is still being calculated. Using a Callback function is a way to solve this problem:

```javascript
function calculateSumAfter2Sec(a, b, callback) {
  setTimeout(function () {
    callback(a + b);
  }, 2000);
}

calculateSumAfter2Sec(1, 2, function (r1) {
  calculateSumAfter2Sec(3, r1, function (r2) {
    calculateSumAfter2Sec(4, r2, function (r3) {
      console.log("Callback sum is: " + r3); //10
    });
  });
});
```
Now 10 is printed as the value of _r3_ because the callback functions were registered to be called when the event has been processed. The problem with this approach is that we tend to make multiple calls (e.g. to backends or APIs) and each of them depends on the previous call.
So, the structure of the code tends to look like a pyramid. This is what is called callback hell or pyramid of doom. Promises were designed to overcome this.    

The Promise object represents the eventual completion (or failure) of an asynchronous operation and its resulting value.

With Promises you can simply chain the calls to get the same result:

```javascript
function calculateSumAfter2SecWithPromises(a, b) {
  return new Promise((resolve, reject) => {
    setTimeout(function () {
      resolve(a + b);
    }, 2000);
  });
}

calculateSumAfter2SecWithPromises(1, 2)
  .then((r1) => calculateSumAfter2SecWithPromises(3, r1))
  .then((r2) => calculateSumAfter2SecWithPromises(4, r2))
  .then((r3) => console.log("Promises sum is: " + r3));
```

Full code [here](https://codesandbox.io/s/eloquent-sky-ovr98?file=/src/index.js)

**Describe the async/await keywords**	

Async functions are instances of the `AsyncFunction` constructor, and the await keyword is permitted within them. The async and await keywords enable asynchronous, promise-based behavior to be written in a cleaner style, avoiding the need to explicitly configure promise chains.
Back to the _calculateSumAfter2Sec_ example:
```javascript
function calculateSumAfter2SecWithAA(a, b) {
  return new Promise((resolve, reject) => {
    setTimeout(function () {
      resolve(a + b);
    }, 2000);
  });
}

async function asyncCall() {
  const r1 = await calculateSumAfter2SecWithAA(1, 2);
  const r2 = await calculateSumAfter2SecWithAA(3, r1);
  const r3 = await calculateSumAfter2SecWithAA(4, r2);
  console.log("async/await sum is: " + r3);
}

asyncCall();
```
Because of _await_ keyword, _asyncCall()_ will be frozen until _calculateSumAfter2SecWithAA()_ is completed. If we remove the await keyword, the execution continues and prints undefined.

**What is the lexical scope?**

This [article](https://dmitripavlutin.com/javascript-scope/) explains the different kinds of scopes in Javascript.
A general definition of scope is: scope is a policy that manages the accessibility of variables.

JavaScript and other imperative languages like C, C#, and Java implement a scoping mechanism named lexical scoping (or static scoping). Lexical scoping means that the accessibility of variables is determined statically by the position of the variables within the nested function scopes. On the other hand, functional languages tend to implement dynamic scope. Dynamic scoping means that when a symbol is referenced, the compiler/interpreter will walk up the symbol-table stack to find the correct instance of the variable to use.

Here an example in Javascript using static scope: 
```javascript
let b = 5;
function foo() {
   let a = b + 5;
   return a;
}
 
function bar() {
   let b = 2;
   return foo();
}
 
foo(); // returns 10
bar(); // returns 10
```
In the example, the lexical scope of foo() consists of the global scope, which is the scope where it was declared. _bar()_ returns 10 because _foo()_ is declared in the same scope where _b = 5_. See what happens when _bar()_ declares and returns its own _foo()_ function: 

```javascript
let b = 5;
function foo() {
   let a = b + 5;
   return a;
}
 
function bar() {
   let b = 2;
   function foo() {
     let a = b + 5;
     return a;
   }
   return foo();
}

foo(); // returns 10
bar(); // returns 7
```  
Now _bar()_ returns 7 because _foo()_ is declared in the same scope where _b = 2_.

Here a similar program using dynamic scope:
```javascript
int b = 5;
int foo() {
   int a = b + 5;
   return a;
}
 
int bar() {
   int b = 2;
   return foo();
}
 
int main() {
   foo(); // returns 10
   bar(); // returns 7
   return 0;
}

foo(); // returns 10
bar(); // returns 7
```
Here _bar()_ returns 7 because the closest declaration of _b_ when _foo()_ is called is _b = 2_

**What is Closure in Javascript?**

When you create a function in Javascript, a closure is created and gives you access to the outer scope from inside the function and remembers the lexical environment it was declared.  

Consider the example:
```javascript
function sum(x) {
   return (y) => x+y;
}

let sum5 = sum(5);
let sum10 = sum(10);
console.log(sum5(2)); // 7
console.log(sum10(2)); // 12
```
add5 and add10 are both closures. They share the same function body definition but store different lexical environments. In add5's lexical environment, x is 5, while in the lexical environment for add10, x is 10.

**What's the difference and use cases for let and var in Javascript?**

The main difference is scoping rules, hoisting, global context, and redeclaration.
* Scoping Rules: Variables declared by _var_ keyword are scoped to the immediate function body (hence the function scope) while _let_ variables are scoped to the immediate enclosing block denoted by _{ }_ (hence the block scope).

```javascript
function run() {
  var foo = "Foo";
  let bar = "Bar";

  console.log(foo, bar); // Foo Bar

  {
    let baz = "Bazz";
    console.log(baz); // Bazz
  }

  console.log(baz); // ReferenceError
}

run();
```
* Hoisting: While variables declared with _var_ keyword are hoisted (initialized with _undefined_ before the code is run) which means they are accessible in their enclosing scope even before they are declared:

```javascript
function run() {
  console.log(foo); // undefined
  var foo = "Foo";
  console.log(foo); // Foo
}

run();
```

_let_ variables are not initialized until their definition is evaluated. Accessing them before the initialization results in a _ReferenceError_. A _let_ variable is said to be in the "temporal dead zone" from the start of the block until the initialization is processed.

```javascript
function checkHoisting() {
  console.log(foo); // ReferenceError
  let foo = "Foo";
  console.log(foo); // Foo
}

checkHoisting();
```

* Global Context: At the top level, _let_, unlike _var_, does not create a property on the global object:
```javascript
var foo = "Foo";  
let bar = "Bar"; 

console.log(window.foo); // Foo
console.log(window.bar); // undefined
```

* Redeclaration: In strict mode, _var_ will let you re-declare the same variable in the same scope while _let_ raises a _SyntaxError_.
```javascript
'use strict';
var foo = "foo1";
var foo = "foo2"; // No problem, 'foo' is replaced.

let bar = "bar1";
let bar = "bar2"; // SyntaxError: Identifier 'bar' has already been declared
```

**How parameters are passed to a Javascript function?**

In JavaScript, you cannot pass parameters by reference; that is, if you pass a variable to a function, its value is copied and handed to the function (pass by value). Therefore, the function can't change the variable. If you need to do so, you must wrap the value of the variable (e.g., in an array).

```javascript
function incRef(numberRef) {
  numberRef[0]++;
}
var n = [7];
incRef(n);
console.log(n[0]);  // 8
```

**Is Javascript single-threaded or multithreaded?**

In the context of programming, Parallelism is the utilization of multiple threads in an operating system. Routines are able to run at the same time regardless of execution order. JavaScript, however, is single-threaded and only one line of code can be executed at any given time.

Javascript is non-blocking. It means that your program can wait for I/O while it processes something else. Javascript uses events and callbacks to notify your program that an I/O operation is finished. However, there are some examples of blocking operations in Javascript, such as the _alert_ function.

**Suppose you need to run a time-consuming operation on your website, such as calculating the factorial of a big number. What can you do to avoid the page being frozen while the calculation is performed?**

You can run the time-consuming operation in a distinct run flow using the _Worker_ object. You can create as many Workers as you need. The following example uses a _Worker_ to calculate prime numbers in a given interval:

```javascript
var worker = new Worker("PrimeWorker.js");
```

_PrimeWorker.js_ contains the time-consuming operation executed in the background. 

Web pages and web workers communicate by exchanging messages. To send data to a worker, you call the worker's _postMessage()_ method:

```javascript
worker.postMessage(myData);
```

In the example, the page uses _postMessage()_ to send the number interval to the Worker:

```javascript
worker.postMessage(
  { from: 1,
    to: 20000 }
);
```

And _PrimeWorker.js_ sends the result back to the main page:

```javascript
  // Using that number range, perform the prime number search.
  var primes = findPrimes(fromNumber, toNumber);

  function findPrimes(from, to) { ... }

  // Now the search is finished. Send back the results.
  postMessage(primes);
```  

Getting data from the worker in the main page:

```javascript
worker.onmessage = function(event){
  document.getElementById("result").innerHTML = event.data;
};
```



![Worker](https://miro.medium.com/max/589/1*DxjFOClEMAbh3XKzLJOEvQ.png)


The code that a worker runs is always stored in a separate JavaScript file. This design discourages newbie programmers from writing web worker code that attempts to use global variables or directly access elements on the page. Neither of these operations is possible. Why? Because bad things can happen if more than one thread attempts to manipulate the same data at the same time (race conditions). 

Check this [article](https://www.w3schools.com/html/html5_webworkers.asp) about Workers.

**What's the difference between Javascript prototype and inheritance in other languages?**

JavaScript is a bit confusing for developers experienced in class-based languages (like Java or C++), as it is dynamic and does not provide a class implementation per se (the _class_ keyword is introduced in ES2015, but is syntactical sugar, JavaScript remains prototype-based).

When it comes to inheritance, JavaScript only has one construct: objects. Each object has a private property that holds a link to another object called its prototype. That prototype object has a prototype of its own, and so on until an object is reached with null as its prototype. By definition, null has no prototype and acts as the final link in this prototype chain.

The _extends_ keyword creates a prototype chain behind the scenes:
```javascript
class Polygon {
}

class Square extends Polygon {
}  
console.log(square.__proto__) //Polygon {...} 
```

This is the prototype chain of some Javascript structures:
![Prototype chain](https://i.stack.imgur.com/d4bDt.png)

**Implement the following method:**
```javascript
"hello".repeat(3)
// output: hellohellohello
```

```javascript
String.prototype.repeat = function(n) {
  let result = '';
  for (let i = 0; i < n; ++i) {
      result += this;
  }
  console.log(result);
}

'hello'.repeat(3); //hellohellohello
```

**Why the result of _String.prototype.repeat_ is wrong if we use an arrow function instead?**

In regular functions, the "this" keyword represented the object that called the function, which could be the window, the document, a button or whatever. In the previous example, the object calling the method is 'hello'. Then, "this" corresponds to 'hello' in this case. With arrow functions, the "this" keyword always represents the object that defined the arrow function.

```javascript
String.prototype.repeat = (n) => {
  let result = '';
  for (let i = 0; i < n; ++i) {
      result += this;
  }
  console.log(result);
}

'hello'.repeat(3); //[object Window][object Window][object Window]
```

If you run it in the Chrome browser console, the result is [object Window] because the arrow function is defined in the scope of Window object.

**What is the first-class citizen in Javascript?**

Functions in JavaScript are first-class citizens. What does first-class citizenship mean in general? First-class citizenship, within the world of programming, means that a given entity (such as a function) supports all the operational properties inherent to other entities; properties such as being able to be assigned to a variable, passed around as a function argument, returned from a function, etc. Basically, first-class citizenship simply means "being able to do what everyone else can do".

Take a look at the types of some structures in Javascript:

```javascript
typeof(Array) //"function"
typeof(Object) //"function"
let f = function(){}
typeof(f) //"function"
typeof(f.prototype) //"object"
typeof([]) //"object"
typeof({}) //"object"
let obj = new Object();
typeof(obj) //"object"
class Polygon {...}
typeof(Polygon) //"function"
```

Remember this: almost everything in Javascript is an object, including functions.

BUT JavaScript-objects:
* are NOT the same creatures as the 'objects' in other object-oriented-languages. An object in JS is simply a hashmap with key-value pairs. A key is always a string, and a value can be anything including strings, integers, booleans, functions, other objects, etc.
* all have a function of creation (its constructor).
* all INHERIT the members of the prototype-object of its constructor and this is its prototype.
* all functions are objects BUT NOT all objects are functions.
* strings, numbers, booleans are primitives, not objects.
* unlike objects, primitive values are immutable.
* functions have a scope, objects NOT (a design flaw in my opinion).
* Object, Function, Array, String, ... with first CAPITAL are functions.
* the name 'instance' in JS has a different meaning from the name 'instance' in knowledge-theory where an instance inherits the attributes of its generic-concept. In JS it denotes only its constructor. JavaScript got the name 'instance' from the 'class-based-inheritance' OO language (Java) where it is an appropriate name because those objects inherit the attributes of classes. A better name for the JS-keyword 'instanceof' is 'objectof'.

**How to implement reactive programming in Javascript?**


Advanced topics in [1](https://blog.sessionstack.com/how-does-javascript-actually-work-part-1-b0bacc073cf), [2](https://blog.sessionstack.com/how-javascript-works-inside-the-v8-engine-5-tips-on-how-to-write-optimized-code-ac089e62b12e) and [3](https://blog.sessionstack.com/how-javascript-works-memory-management-how-to-handle-4-common-memory-leaks-3f28b94cfbec)
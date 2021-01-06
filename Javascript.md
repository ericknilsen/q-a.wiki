


**What are the differences between Callbacks and Promises? How Promises solve the callback hell problem?**

A Callback is a function passed as an argument to another function:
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

[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises](Reference)

The Promise object represents the eventual completion (or failure) of an asynchronous operation and its resulting value.

Before Promises, to be able to use the result of an asyncronous calls into another callback in sequence, you had to implement the callbacks inside the others, what is called callback hell or pyramid of doom: 

```javascript
doSomething(function(result) { 
   doSomethingElse(result, function(newResult) { 
      doThirdThing(newResult, function(finalResult) { 
         console.log('Got the final result: ' + finalResult); 
      },failureCallback); 
   }, failureCallback); 
}, failureCallback);
```
With Promises you can simply chain the callbacks to get the same result:

```javascript
doSomething().then(function(result) { 
   return doSomethingElse(result); 
}).then(function(newResult) { 
   return doThirdThing(newResult); 
}).then(function(finalResult) { 
   console.log('Got the final result: ' + finalResult); 
}).catch(failureCallback);
```
	
**Describe the async/await keywords**	

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function

Async functions are instances of the AsyncFunction constructor, and the await keyword is permitted within them. The async and await keywords enable asynchronous, promise-based behavior to be written in a cleaner style, avoiding the need to explicitly configure promise chains.

```javascript
function resolveAfter2Seconds() {
   return new Promise(resolve => {
      setTimeout(() => {
         resolve('resolved');
      }, 2000);
   });
}

async function asyncCall() {
   console.log('calling');
   const result = await resolveAfter2Seconds();
   console.log(result);
   // expected output: "resolved"
}

asyncCall();
```
Because of await keyword, asyncCall() will be frozen until resolveAfter2Secouds() is completed. If we remove await, the execution continues and prints undefined.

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

**Is Javascript single-threaded or multithreaded?**

In the context of programming, Parallelism is the utilization of multiple threads in an operating system. Routines are able to run at the same time regardless of execution order. JavaScript, however, is single-threaded and only one line of code can be executed at any given time.

Javascript is non-blocking. It means that your program can wait for I/O while it processes something else. Javascript uses events and callbacks to notify your program that an I/O operation is finished. 

**How does Event Loop work in Javascript?** https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/EventLoop

The Event Loop has one simple job — to monitor the Call Stack and the Callback Queue. If the Call Stack is empty, it will take the first event from the queue and will push it to the Call Stack, which effectively runs it.
Such an iteration is called a tick in the Event Loop. Each event is just a function callback.

Javascript processes events in a sincronous way from an event queue (FIFO): 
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

[Reference](https://blog.sessionstack.com/how-javascript-works-event-loop-and-the-rise-of-async-programming-5-ways-to-better-coding-with-2f077c4438b5)

**How parameters are passed to a Javascript function?**

**What's the difference and use cases for let and var in Javascript?**

**What's the difference between Javascript prototype and inheritance in other languages?**

**Implement the following method:**
```javascript
“hello”.repeatstring(3)
// output: hellohellohello
```
 
**How to implement reactive programming in Javascript?**






**What are the differences between Callbacks and Promises? How Promises solve the callback hell problem?**

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises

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

The Promise object represents the eventual completion (or failure) of an asynchronous operation and its resulting value.

Before Promises, to be able to use the result of an asyncronous calls into another callback in sequence, you had to implement the callbacks inside the others, what is called callback hell: 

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

Javascript processes events in a sincronous way from an event queue (FIFO): 
```javascript
while (queue.waitForMessage()) { 
   queue.processNextMessage(); 
}
```

Every time a new event is triggered (e.g. button clicked), a new message is added to the queue. Every message is fully processed before it processes a new one. 


**How parameters are passed to a Javascript function?**

**What's the difference and use cases for let and var in Javascript?**

**What's the difference between Javascript prototype and inheritance in other languages?**

**Implement the following method:**
```javascript
“hello”.repeatstring(3)
// output: hellohellohello
```
 
**How to implement reactive programming in Javascript?**

Implemente o método abaixo:




What's the difference between a Directive and a Component Angular?

Directives add behaviour to an existing DOM element or an existing component instance. One example use case for a directive would be to log a click on an element:

import {Directive} from '@angular/core'; 

@Directive({ 
selector: "[logOnClick]", 
hostListeners: { 'click': 'onClick()', }, 
}) 
class LogOnClick { 
constructor() {} 
onClick() { console.log('Element clicked!'); } 
}
	
Which would be used like so:

<button logOnClick>I log when clicked!</button>

A component, rather than adding/modifying behaviour, actually creates its own view (hierarchy of DOM elements) with attached behaviour. 

import {Component, View} from '@angular/core'; 
@Component({ 
selector: 'contact-card', 
template: `<div> <h1>{{name}}</h1> <p>{{city}}</p> </div>` 
}) 
class ContactCard { 
@Input() name: string 
@Input() city: string 
constructor() {}
 }

Which would be used like so:
<contact-card [name]="'foo'" [city]="'bar'"></contact-card>


What's the difference between one-way-data-binding and two-way-data-binding in Angular?
https://angular.io/guide/two-way-binding

In a parent/children relationship between components, a two-way-data-binding is observed when the data flow in both ways. It's performed when the parent sends a value to the child throught an @Input and receives a value from an @Output event from the child

Parent:
<app-sizer [(size)]="fontSizePx"></app-sizer>

Child:
export class SizerComponent {

  @Input()  size: number | string;
  @Output() sizeChange = new EventEmitter<number>();
}

In forms, a two-way-data-binding is implemented by NgModel in template-driven forms.

import { Component } from '@angular/core';

@Component({
  selector: 'app-template-favorite-color',
  template: `
    Favorite Color: <input type="text" [(ngModel)]="favoriteColor">
  `
})
export class FavoriteColorComponent {
  favoriteColor = '';
}

Difference between template-driven and reactive forms:
https://angular.io/guide/forms-overview


Descreva o ecossistema do Node.

Quais as diferenças entre AngularJS, Angular 2+ e React?


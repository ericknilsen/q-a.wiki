**Describe the main elements of Angular Workspace and project file structure.**

![Angular](https://www.techgeeknext.com/img/angular-spring-boot/angular-project%20structure.png)

* **package.json** provides npm dependencies configuration that is available to all projects in the workspace. The content in **node_modules** depends on this file.
* **package-lock.json** provides version information for all packages installed into **node_modules** by the npm client. If you use the yarn client, this file will be yarn.lock instead. This file keeps specific dependency versions, preventing installation errors if a new version of the dependency is released. While **node_modules** should never be committed to a repository, it's a good practice to commit **package-lock.json**.   
* **karma.js** contains the configuration for testing with Karma. For example, if you need to run your unit tests in different threads to improve performance, this is the file to be changed by adding
```javascript
parallelOptions: {
  executors: 4,
  shardStrategy: 'round-robin'
}
```
End to end and unit tests are spec files: *.spec.js.
* **main.js** is the main entry point for your application. It compiles the application with the JIT compiler and bootstraps the application's root module (AppModule) to run in the browser. 
* **tsconfig.json** has the Typescript configuration options. Among other options, you can define the path for the compiled Javascript files using 'outDir' key. 

**What is Typescript? What are the advantages of using such a language?**

**How navigation works in Angular?**

**Give some examples and usages of two built-in directives.**

**How to implement dependency injection in Angular?**

**What are Observables? Give some real use cases.**

**What's the difference between Subject and RepeatableSubject?**

**How to send data from and to a Component?**

**What's the difference between a Directive and a Component in Angular?**

Directives add behavior to an existing DOM element or an existing component instance. One example use case for a directive would be to change the element style background:

```javascript
//#src/app/myDirective/MyErrorDirective.ts
import { Directive, ElementRef } from "@angular/core";

@Directive({
  selector: "[my-error]"
})
export class MyErrorDirective {
  constructor(elr: ElementRef) {
    elr.nativeElement.style.background = "red";
  }
}
```
	
Which would be used like so:

```html
//#src/app/app.component.html
<h1 my-error>Hello {{name}}</h1>
```

See the full code [here](https://codesandbox.io/s/admiring-turing-7fqkg).

A component, rather than adding/modifying behavior, actually creates its own view (hierarchy of DOM elements) with attached behavior. 

```javascript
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
```

Which would be used like so:
```html
<contact-card [name]="'foo'" [city]="'bar'"></contact-card>
```

**What's the difference between one-way-data-binding and two-way-data-binding in Angular?**
https://angular.io/guide/two-way-binding

In a parent/children relationship between components, a two-way-data-binding is observed when the data flow in both ways. It's performed when the parent sends a value to the child through an @Input and receives a value from an @Output event from the child

Parent:
```html
<app-sizer [(size)]="fontSizePx"></app-sizer>
```

Child:
```javascript
export class SizerComponent {
  @Input()  size: number | string;
  @Output() sizeChange = new EventEmitter<number>();
}
```

A two-way-data-binding is implemented by NgModel in template-driven forms.

```javascript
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
```

**What's the difference between template-driven and reactive forms?**
https://angular.io/guide/forms-overview

**How to validate forms in Angular?**

**When an Angular component changes, how do other components in the components tree are notified of the change?**

 
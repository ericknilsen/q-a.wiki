**What's the difference between a Directive and a Component Angular?**

Directives add behaviour to an existing DOM element or an existing component instance. One example use case for a directive would be to log a click on an element:

```javascript
import {Directive} from '@angular/core'; 

@Directive({ 
   selector: "[logOnClick]", 
   hostListeners: { 'click': 'onClick()', }, 
}) 
class LogOnClick { 
   constructor() {} 
   onClick() { console.log('Element clicked!'); } 
}
```
	
Which would be used like so:

```html
<button logOnClick>I log when clicked!</button>
```

A component, rather than adding/modifying behaviour, actually creates its own view (hierarchy of DOM elements) with attached behaviour. 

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


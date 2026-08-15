# DOM Text Editor

A simple browser-based text editor created using HTML and JavaScript. This mini project demonstrates how to use the DOM to detect user input and dynamically display the entered text on the webpage.

## Features

* Accepts text through an input field
* Dynamically displays the entered text
* Uses the JavaScript `input` event
* Uses DOM selectors to access HTML elements
* Updates the paragraph without refreshing the page
* Demonstrates the use of `this.value` inside an event listener

## Technologies Used

* HTML5
* JavaScript
* DOM Manipulation
* Event Listeners

## How It Works

The project contains an input field and a paragraph element.

Whenever the user types something into the input field, the `input` event is triggered. JavaScript then gets the current value of the input using `this.value` and places it inside the paragraph using `innerText`.

```javascript
let inp = document.querySelector('input');
let para = document.querySelector('p');

inp.addEventListener("input", function(){
    para.innerText = this.value;
});
```

## Concepts Practiced

* `document.querySelector()`
* `addEventListener()`
* `input` event
* `this` keyword
* `.value`
* `.innerText`
* DOM manipulation
* Real-time content updating

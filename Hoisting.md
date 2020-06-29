### The JavaScript Interpreter
the Interpreter goes twice through your code when you launch it.

The first run does a safety check and small optimisations of your code. This is where the hoisting occurs.
The second run is where it actually runs the code, and goes through the code line by line.

### What is hoisting
Hoisting is when the JavaScript interpreter moves all variable and function declarations to the top of the current scope. What is important is that only the actual declarations are hoisted, so that means that the assignments will be saved without the assignment.
https://www.codingame.com/playgrounds/7974/understanding-hoisting-in-javascript.

With the example below you would expect to have an ReferenceError with because 'bar' is not declared. But because of hoisting, the Interpreter goes through the code in his first run and declares all variables and functions in the top of the code. then he will make his second run and execute the code.

```javascript
'use strict';

console.log(bar);
var bar = 'bar';
console.log(bar);
```

this is what the code will look like when the Interpreter did his first run.

```javascript
'use strict';
var bar;
console.log(bar); // undefined
bar = 'bar';
console.log(bar); // 'bar'
```

## Sources
* Garcia, T. R. (2018, September 4). A brief review of Scoping and Hoisting in JavaScript. Retrieved June 26, 2020, from https://www.freecodecamp.org/news/a-brief-review-of-scoping-and-hoisting-in-javascript-e74c38283b65/

* Wabirached. (unknown). Understanding Hoisting in JavaScript. Retrieved June 26, 2020, from
https://www.codingame.com/playgrounds/7974/understanding-hoisting-in-javascript
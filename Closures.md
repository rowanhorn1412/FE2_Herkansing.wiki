### What is a Closure?
Closures control what is and what isn't in the Scope in a particular function. It also controls which sibling functions are shared with functions in the same scope.

Closures are used in JavaScript for object data privacy, event handlers and callback functions, and in partial applications, currying, and other functional programming patterns.

A closure is the combination of a function bundled together with references to its surrounding state **the lexical environment**. A closure gives you access to an outer function’s scope from an inner function. 

In JavaScript, closures are created every time a function is created.
To use a closure, define a function inside another function and expose it. To make the function work, we need to return it or pass it to another function.
The inner function will have access to the variables in the outer function scope, even after the outer function has returned.

for example:
Inner has a lexical scope closure over that inner scope of outer. This keeps the scope alive for inner to use. The reference that inner has in the outer scope keeps that scope alive. Which means Closure!

```javascript
function out(){
  let a = 'Brandon'

  function in(){
    console.log(a)
  }

  return in
}
const func = out()

func() // 'Branodn'
console.log('Closure exist!')
```


### Sources
* Elliot, E. (Jan 8, 2016) Master the JavaScript Interview: What is a Closure? Retrieved on 26 June, 2020, from https://medium.com/javascript-scene/master-the-javascript-interview-what-is-a-closure-b2f0d2152b36

* DamCosset (nvt) Explaining Closures. Retrieved on 28 June, 2020, from https://www.codingame.com/playgrounds/5339/explaining-closures
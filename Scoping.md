## What does Scoping mean? 
Scope is the accessibility of variables, functions, and objects in some particular part of your code during runtime. In other words, scope determines the visibility of variables and other resources in areas of your code.

In the JavaScript language there are two types of scopes:

* Global Scope
* Local Scope

### Global Scope
When you have a variable declared outside of the function itself. so it means you can grab that variable form anywhere in your Javascript code. 

```javascript
Let itsGlobal = 'Who is there?';

function knockKnock
console.log(itsGlobal);

knockKnock();
// console.log gives Who is there?
```

### Local Scope
When you have a Local scope the variable is inside the function itself, this means that this variable is only available for this particular function. It can't be used in other functions unless its global scoped or also declared in that other function.


```javascript
function knockKnock() {
   Let itsGlobal = 'Who is there?';
   console.log(itsLocal);
}

knockKnock();
// console.log gives Who is there?
```

### Sources
* Ahmed, H. (February 15, 2017) Understanding Scope in JavaScript. Retrieved form https://scotch.io/tutorials/understanding-scope-in-javascript
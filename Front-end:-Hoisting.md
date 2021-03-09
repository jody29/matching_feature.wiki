# Hoisting

Hoisting is JavaScript's default behavior of moving all declarations to the top of the current scope.
A variable can be declared after it has ben used in JavaScript.

```js
name = 'jody'; // Assign jody to name

console.log(name) // output is jody

var name; // declare variable name
```
This is different when defining variables with ``let`` or ``const``. These variables are hoisted to the top of the block, but not initialized. This means that JavaScript will recognize the variable, but you won't be able to use it until you have declared the variable.

When using a ``let`` variable before it is declared, you will get a ``ReferenceError``.
```js
name = 'jody'; // Assign jody to name

console.log(name); // ReferenceError

let name; // Declare let variable after using it
```
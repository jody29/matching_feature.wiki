# Scope
Scope in JavaScript refers to the current context of code, which determines the accessibility of variables to JavaScript. The two types of scope are local and global:

* Global variables are those declared outside of a block
* Local variables are those declared inside of a block

Global scope lives as long as your application runs. Local scope lives as long as your function runs.

### Global Scope
Global scope are variables that can be called trough the whole application.
```
// Global variable is defined outside the function
let name = 'jody';

// The global variable can be used in every function
function myFunction() {
  console.log(name);
  // returns jody
};
```

### Function Scope
Function scope is when the variable is declared inside a function. This variable can only be used inside this function.
```
function myFunction() {
  let name = 'jody';
  console.log(name)
  // returns jody
};

console.log(name);
// returns Uncaught ReferenceError: currentLang is not defined
```

### Block Scope
A code block in JavaScript defines a scope for variables declared using ``let`` and ``const``. When using ``let`` and ``const`` inside a code block, you won't be able to acces these variables outside the code block. When using ``var`` inside a code block, you will be able to acces this variabel. This is because ``var`` is not local scope protected. 
```
if (true) {
  var name = 'jody'; // name is global scoped because it is a var
  let hobby = 'football'; // hobby is local scoped because it is a let
  const age = 21; // age is local scoped because it is a const
}

console.log(name); // returns jody
console.log(hobby); // returns Uncaught ReferenceError: currentLang is not defined
console.log(age); // returns Uncaught ReferenceError: currentLang is not defined
``` 
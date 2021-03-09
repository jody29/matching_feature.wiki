# Closures
A closure is the combination of a function bundled together with references to its surrounding state. In other words, a closure gives you access to an outer function’s scope from an inner function. In JavaScript, closures are created every time a function is created, at function creation time.

Below you can see that the ``function init()`` creates the name variable. After it created the name variable, it creates the ``function displayName()``. This is the inner function. It will alert name. Because this is an inner function, it can use the variable of the outer function.

```js
function init() {
  var name = 'Jody'; // name is a local variable created by init
  function displayName() { // displayName() is the inner function, a closure
    alert(name); // use variable declared in the parent function
  }
  displayName();
}
init();
```

Closures can be  useful because they let you associate data with a function that operates on that data. This has obvious parallels to object-oriented programming, where objects allow you to associate data with one or more methods.

Consequently, you can use a closure anywhere that you might normally use an object with only a single method.
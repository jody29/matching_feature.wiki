# Context
Context is always the value of the ``this`` keyword which is a reference to the object that “owns” the currently executing code or the function where it’s looked at. We know that window is a global object in the browser so if we type ``this`` in the console and it should return window object, which it does.

### Execution Context
Execution context is the ‘environment’ or scope in which a function executes in. Every time a function is called, a new execution context is created. Every call to an execution context has 2 stages

* Creation — when the function is called
* Activation — when the function is executed

The value of ``this`` is determined at creation phase, not at the time of execution. However, ``this`` determination rule remains the same.

### Change Context
We can change context by using a ``call()``, ``apply()`` or ``bind()`` method.

**Call()** <br>
The Call method takes in multiple arguments. But the first argument should always be the context you want to change. After the first one you can pass in any number of comma-seperated values.
```js
foo.call(context, param1, param2, param3)
```

**Apply()** <br>
The Apply method only takes in two arguments. The first one is the context you want to change. The second one is the value or array you want to apply to the context.
```js
foo.apply(conext,[param1, param2, param3]
```

**Bind()** <br>
It returns a new function which is permanently bound to the first argument of bind regardless of how the function is being used. Bind doesn’t invoke the bound function immediately, rather it returns a new function we can run later.
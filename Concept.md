This library compliments direct work with DOM elements, adding only the most basic tools, to make your JavaScript code easier to manage, reuse and distribute.

At its very core sits the notion of a `controller`, which is a function linked to a DOM element, giving you a level of isolation that's typical for reusable components:

```html
<div e-bind="myController">
```
Implementing the controller, and registering it:
```js
excellent.addController('myController', function() {
    // controller implementation

    // this.node = the DOM Element this controller is linked to,
    // so it can be accessed and modified directly.
});
```

And you can assign any number of controllers to an element, via a comma-separated list, which inspires
creation of controllers that are simple and highly reusable:

```html
<div e-bind="movable, collapsible, fadeOut">
```

For more on reusable controllers, see [Modules](https://github.com/vitaly-t/excellent/wiki/Modules).

---

Large UI frameworks are known to rely on data binding for data watching, exchange and parameterization, which often creates issues with performance, plus HTML riddled with custom attributes that use some gibberish-like syntax.

This library's intent is to keep you away from all that. And this is what it offers instead:

* You only use attribute `e-bind`, set to the names of controllers that modify it.
* Each controller has direct access to its DOM element, free to modify it as needed.
* Controllers communicate with each other directly, so data binding is not needed.

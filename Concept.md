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
    // as the controller is to work with its element directly.
});
```

And you can assign any number of controllers to an element, via a comma-separated list, which inspires
creation of controllers that are simple and highly reusable:

```html
<div e-bind="movable, collapsible, fadeOut">
```

For more on reusable controllers, see [Modules](https://github.com/vitaly-t/excellent/wiki/Modules).

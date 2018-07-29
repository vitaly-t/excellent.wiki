This library compliments direct work with DOM elements, adding only the most basic tools, to make your JavaScript code easier to manage, reuse and distribute.

At its very core sits the notion of a `controller`, which is a function linked to a DOM element, giving you a level of control and isolation that's typical for reusable components:

```html
<div e-bind="myController">
```
> :information_source: <i>Such an element is then often referred to in this library as `controlled element`.</i>

In order to become accessible, each controller needs to be registered:
```js
excellent.addController('myController', function(ctrl) {
    // this = ctrl

    // And here you implement your controller...

    // this.node = the DOM Element this controller is linked to,
    // so this controller can work with its element directly.
});
```

And you can assign any number of controllers to an element, via a comma-separated list, which inspires
creation of controllers that are simple and highly reusable:

```html
<div e-bind="movable, collapsible, fadeOut">
```

For more on reusability of controllers, see [Modules](https://github.com/vitaly-t/excellent/wiki/Modules) and [Inheritance](https://github.com/vitaly-t/excellent/wiki/Inheritance).

## Rationale

Large UI frameworks are known to rely on data binding for data watching, exchange and parameterization, which often creates issues with performance, along with HTML full of custom attributes that use complex syntax.

This library's intent is to keep you away from all that, offering you the following instead:

* You only use attribute `e-bind`, set to the names of controllers that modify it.
* Each controller is given direct access to its DOM element, to modify it freely.
* Controllers communicate with each other directly, no need for data binding.

## Reusability

This library can be used with any other framework side-by-side, without conflicts.

This means you can create whole libraries of reusable components that you can easily integrate
into any existing project, a since all your code here works directly with DOM, they will just work,
right out of the box.

Time to move on to [Getting Started](https://github.com/vitaly-t/excellent/wiki/Getting-Started) ;)

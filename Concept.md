This library compliments direct work with DOM elements, adding only the most basic tools, to make your JavaScript code easier to manage, reuse and distribute, and to be [very fast](https://github.com/vitaly-t/excellent/wiki/Performance).

At its very core sits the notion of a `controller`, which is a function linked to a DOM element, giving you a level of control and isolation that's typical for reusable components:

```html
<div e-bind="myController">
```
> :information_source: <i>Such an element is then often referred to in this library as `controlled element`.
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;You can also use HTML5-compliant syntax for this data attribute: `data-e-bind`.

In order to become accessible, each controller needs to be registered:
```js
excellent.addController('myController', function(ctrl) {
    // this = ctrl

    // And here you implement your controller...

    // this.node = DOM Element this controller is linked to,
    //             to be accessed and modified directly.
});
```

And you can assign any number of controllers to an element, via a comma-separated list, which inspires
creation of simpler and more reusable controllers:

```html
<div e-bind="movable, collapsible, fadeOut">
```

## Reusability

This library can be used along with any other framework, side-by-side, without conflicts.

This means you can create whole libraries of reusable components or widgets that you can easily integrate
into any existing project, a since all your code here works directly with DOM, they will just work,
right out of the box. See also [Modules](https://github.com/vitaly-t/excellent/wiki/Modules) and [Inheritance](https://github.com/vitaly-t/excellent/wiki/Inheritance).

If you like the overall idea so far, then let's move on to [Getting Started](https://github.com/vitaly-t/excellent/wiki/Getting-Started) ;)

## Performance

What makes this library so great in terms of the performance - see the [Performance] page.

## Simplicity

Large UI frameworks are known to rely on model bindings, to watch and react to data changes, and for parameterization, which often creates issues with performance, along with HTML full of custom attributes that use complex syntax.

This library keeps you away from that, offering the following instead:

* You only use attribute `e-bind`, assigned to the names of controllers.
* Each controller is given direct access to its DOM element, to modify it freely.
* Controllers communicate with each other directly, so no need for model binding.
 
[Performance]:https://github.com/vitaly-t/excellent/wiki/Performance

DOM has evolved a lot in recent years, let's call it post-IE9 era. And many developers find inspiration playing with it directly, because it is quite simple, really.

But it usually doesn't go far beyond just playing, because in order to build something useful, the basic DOM is missing certain elements that are essential to building an app or a component:

* A way to abstract a piece of code into a component
* A way for one component to extend functionality of another
* A way for components to communicate with each other
* A way to organize / group / modulate components
* A way to link a component to a DOM element
* A way for components to monitor their lifespan

Those are just at the top of the list. And to make matters worse, raw DOM is slow. That's why UI frameworks
go an extra mile either shadowing DOM or minimizing interaction with it otherwise.

This library compliments direct work with DOM elements, while offering the fundamental set of tools - the necessary minimum to solve all of the issues listed above. And it makes sure that your work with DOM is as fast as it can be (see the [Performance](https://github.com/vitaly-t/excellent/wiki/Performance) considerations).

---

At the very core of this library sits the notion of a `controller`, which is a function or class linked to a DOM element via an isolated scope, giving you a level of control typical for reusable components:

```html
<div e-bind="myController">
```
> :information_source: <i>Such an element is often referred to in this library as a `controlled element`.
<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Alternative syntax `data-e-bind` is also supported, for HTML5 compliance.

An application-level controller becomes available when it is registered with [addController]:

```js
excellent.addController('myController', function(ctrl) {
    // this = ctrl

    // And here you implement your controller...

    // this.node = DOM Element this controller is bound to,
    //             so you can work with it directly.
});
```
...while controllers inside modules are available automatically. See [Modules].

And you can assign any number of controllers to an element, via a comma-separated list, so you can create
simpler and more reusable controllers:

```html
<div e-bind="movable, collapsible, fadeOut">
```

## Reusability

This library can be used along with any other framework, side-by-side, without conflicts.

This means you can create whole libraries of reusable components or widgets that you can easily integrate
into any existing project, and since all your code here works directly with DOM, they will just work,
right out of the box. See also [Modules](https://github.com/vitaly-t/excellent/wiki/Modules) and [Inheritance](https://github.com/vitaly-t/excellent/wiki/Inheritance).

If you like the overall idea so far, then let's jump into [Getting Started](https://github.com/vitaly-t/excellent/wiki/Getting-Started) ;)

[Performance]:https://github.com/vitaly-t/excellent/wiki/Performance
[addController]:https://vitaly-t.github.io/excellent/ERoot.html#addController
[Modules]:https://github.com/vitaly-t/excellent/wiki/Modules

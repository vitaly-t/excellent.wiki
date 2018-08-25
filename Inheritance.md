A controller can inherit from other controllers, to extend their functionality:

```js
app.addController('myController', function(ctrl) {

    // optional dependency diagnostics:
    this.depends(['anotherController']);

    this.onInit = function() {

        var extCtrl = this.extend('anotherController'); // extending controller
        // extCtrl = this.node.controllers.anotherController

        // You add your own functionality here as needed...
    };
});
```

A controller can extend any number of controllers this way, either by calling [extend] multiple times,
or by passing it multiple controllers at once:

```js
app.addController('myController', function(ctrl) {

    // optional dependency diagnostics:
    this.depends(['ctrlName1, ctrlName2', 'ctrlName3']);

    this.onInit = function() {
       
        var extCtrls = this.extend(['ctrlName1, ctrlName2', 'ctrlName3']);
        // extCtrls[0] = this.node.controllers.ctrlName1
        // extCtrls[1] = this.node.controllers.ctrlName2
        // extCtrls[2] = this.node.controllers.ctrlName3
    };
});
```

Optional dependency diagnostics [depends] is mainly useful when controller dynamically generates
<i>controlled elements</i>, i.e. the dependency is dynamic, and not just through inheritance.

## Aliases

Support for inheritance gives also an easy way to aliasing controllers, to avoid use of long-syntax bindings, and for re-configuration at the same time.

If you have a binding like this:

```html
<div e-bind="autoSubmit, module1.validate, module2.warnOnClick"></div>
```

You can alias it with another controller:

```js
app.addController('autoForm', function(ctrl) {
    this.onInit = function() {
        var c = this.extend(['autoSubmit', 'module1.validate', 'module2.warnOnClick']);
        // you can re-configure your controllers c[0], c[1] and c[2] here, if needed
    };
});
```

And then you can reduce your HTML to just this:

```html
<div e-bind="autoForm"></div>
```

See also [online demo](http://plnkr.co/edit/1eb2Y88slO7sNXVJCWug?p=preview).

---

**UPDATE:** Examples below are for academical purposes only, because version 1.2.0 of the library integrated method [addAlias], so you no longer need to implement it yourself.

Implementing a reusable `addAlias` function:

```js
// accepts a single controller or an array of controllers:
function addAlias(name, controllers, cb) {
    app.addController(name, function() {
        this.onInit = function() {
            var c = this.extend(controllers);
            if(typeof cb === 'function') {
                // the caller wants to re-configure controllers
                cb.apply(this, Array.isArray(c) && c || [c]);
            }
        };
    });
}
```

And then you can create an alias with a single line:

```js
addAlias('aliasName', ['controller1', 'controller2']);
```

or re-configure controllers at the same time:

```js
addAlias('aliasName', ['controller1', 'controller2'], function(c1, c2) {
    // this = created alias controller

    c1.someMethod(/* parameters */);
    c2.anotherMethod(/* parameters */);
});
```

[extend]:https://vitaly-t.github.io/excellent/EController.html#extend

See methods [extend], [depends] and [addAlias].

[extend]:https://vitaly-t.github.io/excellent/EController.html#extend
[depends]:https://vitaly-t.github.io/excellent/EController.html#depends
[addAlias]:https://vitaly-t.github.io/excellent/ERoot.html#addAlias

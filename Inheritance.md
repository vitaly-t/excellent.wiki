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

Support for inheritance gives also an easy way to aliasing controllers, to avoid use of long-syntax bindings, and/or for re-configuration.

If you have a repeated binding like this:

```html
<div e-bind="autoSubmit, module1.validate, module2.warnOnClick"></div>
```

You can simply alias it with another controller:

```js
app.addController('autoForm', function(ctrl) {
    this.onInit = function() {
        var c = this.extend(['autoSubmit', 'module1.validate', 'module2.warnOnClick']);
        // you can re-configure your controllers c[0], c[1] and c[2] here, if needed
    };
});
```

So you can reduce your HTML to just this:

```html
<div e-bind="autoForm"></div>
```

See also [online demo](http://plnkr.co/edit/1eb2Y88slO7sNXVJCWug?p=preview).

---

You can even take it a notch further, and implement something like this:

```js
function addAlias(name, controllers) {
    app.addController(name, function() {
        this.onInit = this.extend.bind(this, controllers);
    });
}
```

And then you can create an alias with a single line:

```js
addAlias('aliasName', ['ctrl1', 'ctrl2', ...]);
```
[extend]:https://vitaly-t.github.io/excellent/EController.html#extend

See methods [extend] and [depends].

[extend]:https://vitaly-t.github.io/excellent/EController.html#extend
[depends]:https://vitaly-t.github.io/excellent/EController.html#depends

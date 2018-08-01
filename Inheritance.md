A controller can inherit from other controllers, to extend or override their functionality:

```js
app.addController('myController', function(ctrl) {

    // optional dependency diagnostics:
    this.depends(['anotherController']);

    this.onInit = function() {

        var extCtrl = this.extend('anotherController'); // extending controller
        // extCtrl = new controller created, or an existing one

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
       
        // extending multiple controllers with a single call:
        var extCtrls = this.extend(['ctrlName1, ctrlName2', 'ctrlName3']);

        // extCtrls = array with 3 controllers (either created or existing ones)
    };
});
```

This also allows for dynamic type mutations. A controller can decide at run-time what controllers it wants to extend,
and since the extended controllers can do the same, the final type thus can evolve into anything.

Optional dependency diagnostics is mainly useful when controller dynamically generates
<i>controlled elements</i>, i.e. the dependency is dynamic, and not just through inheritance.

## Aliases

Support for inheritance gives also an easy way to aliasing controllers, so you do not have to use long-syntax bindings.

If you have a binding like this:

```html
<div e-bind="autoSubmitForm, module1.autoValidate, module2.warnOnClick"></div>
```

You can simply alias it with another controller:

```js
app.addController('autoForm', function(ctrl) {
    this.onInit = function() {
        this.extend(['autoSubmitForm', 'module1.autoValidate', 'module2.warnOnClick']);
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

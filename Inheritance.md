A controller can inherit from other controllers, to extend or override their functionality:

```js
excellent.addController('myController', function(/* ctrl */) {
    this.onInit = function() {

        // optional dependency diagnostics:
        this.depends(['anotherController']);

        var extCtrl = this.extend('anotherController'); // extending controller
        // extCtrl = new controller created, or an existing one

        // You add your own functionality here as needed...
    };
});
```

A controller can extend any number of controllers this way, either by calling `extend` multiple times,
or by passing it multiple controllers at once:

```js
excellent.addController('myController', function(/* ctrl */) {
    this.onInit = function() {

        // optional dependency diagnostics:
        this.depends(['ctrlName1, ctrlName2', 'ctrlName3']);

        
        // extending multiple controllers with a single call:
        var extCtrls = this.extend(['ctrlName1, ctrlName2', 'ctrlName3']);

        // extCtrls = array with 3 controllers (either created or existing ones)
    };
});
```

Optional dependency diagnostics is mainly useful when controller dynamically generates
<i>controlled elements</i>, i.e. the dependency is dynamic, and not just through inheritance.

## Aliases

Support for inheritance gives easy way to aliasing controllers, so you do not have to use long-syntax bindings.

If you have a binding like this:

```html
<div e-bind="autoSubmitForm, module1.autoValidate, module2.warnOnClick"></div>
```

You can simply alias it with another controller:

```js
app.addController('autoForm', function() {
    this.onInit = function() {
        this.extend(['autoSubmitForm', 'module1.autoValidate', 'module2.warnOnClick']);
    };
});
```

So you can reduce your HTML to just this:

```html
<div e-bind="autoForm"></div>
```

See also an [online demo](http://plnkr.co/edit/1eb2Y88slO7sNXVJCWug?p=preview).

---

You can even take it a notch further, and even implement something like this:

```js
function createAlias(name, bindings) {
    app.addController(name, function() {
        this.onInit = this.extend.bind(this, bindings);
    });
}
```

And then use it in your code:

```js
createAlias('autoForm', ['autoSubmitForm', 'module1.autoValidate', 'module2.warnOnClick']);
```

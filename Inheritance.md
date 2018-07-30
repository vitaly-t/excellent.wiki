A controller can inherit from other controllers, to extend or override their functionality:

```js
excellent.addController('myController', function(/* ctrl */) {
    this.onInit = function() {

        // optional dependency diagnostics:
        this.depends(['anotherController']);

        var extCtrl = this.extend('anotherController'); // extending controller

        // extCtrl = new controller created, or an existing one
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

Optional dependency diagnostics is particularly useful when controller dynamically generates
<i>controlled elements</i>, i.e. the dependency is dynamic, and not through inheritance.

## Aliases

Inheritance gives way to easy aliasing, so you can use ...

This way you can also alias a list of controllers into a single controller name, for a shorter syntax.

See an [online demo](http://plnkr.co/edit/1eb2Y88slO7sNXVJCWug?p=preview).
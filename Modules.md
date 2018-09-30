A module is an isolated namespace of controllers, to simplify reuse and distribution.

```js
// An isolated module namespace:
//
(function (e) {
    'use strict';

    function myModule(scope) {
        /*
         * this = scope
         *
         * We initialize the module's namespace here,
         * with reusable controller functions.
         */

        this.movable = function (ctrl) {
            // this = ctrl

            // this controller makes the element movable
        };

        this.effects = {
            // within modules, we can use sub-namespaces of any depth

            fadeIn: function (ctrl) {
                // This controller fades in the element when shown
            },
            fadeOut: function (ctrl) {
                // This controller fades out the element when hiding
            }
        };
    }

    // Each module registers itself:
    e.addModule('myModule', myModule);

})(excellent);
```

An application that includes such module can use its controllers by their full name:

```html
<div e-bind="myModule.movable, myModule.effects.fadeIn, myModule.effects.fadeOut">
```

Modules can even be used for non-reusable components, splitting the logic of your application.

And you can also use ES6 classes as controllers - see [Classes].

### Nested Controllers

When this library parses a full controller name, it only cares that the last property is a function. Therefore, within a module, you can also stack controller functions onto each other, thus organizing controllers from generic to more specific ones:

```ts
app.addModule('mod', scope => {

    scope.trees = ctrl => {
        ctrl.node.innerHTML = 'Trees';
    };

    scope.trees.grow = ctrl => {
        ctrl.node.innerHTML = 'Trees Grow';
    };

    scope.trees.grow.tall = ctrl => {
        ctrl.node.innerHTML = 'Trees Grow Tall';
    };

});
```

So you can make use of the controller naming approach that conveys such specifics:

```html
<div e-bind="mod.trees"></div>
<div e-bind="mod.trees.grow"></div>
<div e-bind="mod.trees.grow.tall"></div>
```

This will output in the browser:

```
Trees
Trees Grow
Trees Grow Tall
```

### Modules-Aliases

Sometimes you might use a module to alias controllers from other module(s), for simpler references,
or maybe because you just want different names. Method [getCtrlFunc] is the best way to do it:

```js
app.addModule('local', function() {
    // safe approach (recommended), through parsing:
    this.print = app.getCtrlFunc('printModule.default.showUI');
    this.report = app.getCtrlFunc('reportsModule.fiscal.annual');

    // unsafe approach, through direct reference:
    // this.print = app.modules.printModule.default.showUI;
    // this.report = app.modules.reportsModule.fiscal.annual;
});
```

so you can use the following bindings equally:

```html
<div e-bind="local.print"></div>
<div e-bind="local.report"></div>
```
and
```html
<div e-bind="printModule.default.showUI"></div>
<div e-bind="reportsModule.fiscal.annual"></div>
```

See also:

* [Services]
* [Inheritance]
* [addModule]
* [addAlias]

[addModule]:https://vitaly-t.github.io/excellent/ERoot.html#addModule
[addAlias]:https://vitaly-t.github.io/excellent/ERoot.html#addAlias
[Classes]:https://github.com/vitaly-t/excellent/wiki/Classes
[Services]:https://github.com/vitaly-t/excellent/wiki/Services
[Inheritance]:https://github.com/vitaly-t/excellent/wiki/Inheritance
[getCtrlFunc]:https://vitaly-t.github.io/excellent/ERoot.html#getCtrlFunc

A module is an isolated namespace of controllers, to simplify reuse and distribution.

```js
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

    // Registering every module implemented here:
    e.addModule('myModule', myModule);

})(excellent);
```

An application that includes such module can use its controllers by their full name:

```html
<div e-bind="myModule.movable, myModule.effects.fadeIn, myModule.effects.fadeOut">
```

You can also use modules for non-reusable components, splitting the logic of your application.

See also:

* [Services]
* [Inheritance]
* Method [addModule](https://vitaly-t.github.io/excellent/ERoot.html#addModule)

[Services]:https://github.com/vitaly-t/excellent/wiki/Services
[Inheritance]:https://github.com/vitaly-t/excellent/wiki/Inheritance

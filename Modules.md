Modules extend on the concept of reusable controllers, making them easy to re-distribute.

```js
(function (e) {
    'use strict';

    function myModule(/* self */) {
        /*
        * Module initialization: declares and implements controllers.
        *
        * this = self
        *
        * And you can access services via `e.services`
        * */

        this.movable = function (/* ctrl */) {
            // makes the element movable
        };

        this.effects = {
            fadeIn: function (/* ctrl */) {
                // Fades in the element when shown
            },
            fadeOut: function (/* ctrl */) {
                // Fades out the element when hiding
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

You can also use modules for non-reusable components, splitting the logic of your application,
thus modulating it.

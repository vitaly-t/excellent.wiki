Main purpose of modules is to implement reusable controllers, making them easy to re-distribute.

```js
(function (e) {
    'use strict';

    function myModule(/* self */) {
        /*
        * Module initialization: declares and implements controllers.
        *
        * this = self
        *
        * And you have access to services here via `e.services`
        * */

        this.movable = function (/* ctrl */) {
            // implements a controller that makes an element movable
        };

        this.effects = {
            fadeIn: function (/* ctrl */) {
                // Implements a controller that makes element fade in when shown
            },
            fadeOut: function (/* ctrl */) {
                // Implements a controller that makes element fade out when hiding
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


Modules extend on the concept of reusable controllers, towards easy public distribution.

```js
(function (e) {
    'use strict';

    function myModule(/* self */) {
        /*
        * this = self
        *
        * And you can access services here via `e.services`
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

You can also use modules for non-reusable components, splitting the logic of your application.

See also: [Services] and [Inheritance].

[Services]:https://github.com/vitaly-t/excellent/wiki/Services
[Inheritance]:https://github.com/vitaly-t/excellent/wiki/Inheritance

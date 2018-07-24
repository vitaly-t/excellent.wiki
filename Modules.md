A module implements reusable controllers:

```js
(function (e) {
    'use strict';

    function myModule(/* self */) {
        /*
        * Module initialization happens here on this/self object,
        * for all the controllers this module implements.
        *
        * this = self
        *
        * And you have access to services here via `e.services`
        * */

        this.movable = function (/* ctrl */) {
            // implements a controller that makes an element movable
        };

        this.collapsible = function (/* ctrl */) {
            // implements a controller that makes an element collapsible
        };

        this.effects = {
            fadeOut: function () {
                // Implements a controller that makes element fade out when hiding
            }
        };
    }

    e.addModule('myModule', myModule); // registering the module

})(excellent);
```

An application that includes such module can use its controllers by their full name:

```html
<div e-bind="myModule.movable, myModule.collapsible, myModule.effects.fadeOut">
```

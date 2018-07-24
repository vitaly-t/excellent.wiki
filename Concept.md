This library compliments direct work with DOM elements.

It only adds some basic tools that can make your JavaScript code much easier to manage, reuse and distribute.

At its very core sits the notion of a `controller`, which is a function linked to a DOM element, giving you a level of isolation that's typical for reusable components:

```html
<div e-bind="controllerName">
```

This library compliments direct work with DOM elements, adding only the most basic tools to make your JavaScript code easier to manage, reuse and distribute.

At its very core sits the notion of a `controller`, which is a function linked to a DOM element, giving you a level of isolation that's typical for reusable components:

```html
<div e-bind="controllerName">
```

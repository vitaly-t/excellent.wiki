This document is not part of the official documentation. The author created it to list some possible to-do things, not to forget later.

---

* Consider integrating `MutationObserver` into tests, as suggested [here](https://github.com/thymikee/jest-preset-angular/issues/63).

* Consider adding support for ES6 classes for controllers. See the relevant links:

https://stackoverflow.com/questions/52012099/new-es6-class-instance-from-an-existing-object

And testing for an ES6 class:

* Consider adding `addAlias` from https://github.com/vitaly-t/excellent/wiki/Inheritance

```js
function isClass(func) {
    return typeof func === 'function'
        && /^class\s/.test(Function.prototype.toString.call(func));
}
```

### Components Playground

* [Movable](http://plnkr.co/edit/3oG4d9QqBbZ55wirDAtK?p=preview)


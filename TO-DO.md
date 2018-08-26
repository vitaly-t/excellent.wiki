This document is not part of the official documentation. The author created it to list some possible to-do things, not to forget later.

---

* Consider integrating `MutationObserver` into tests, as suggested [here](https://github.com/thymikee/jest-preset-angular/issues/63).

* Consider adding support for ES6 classes for controllers. See the relevant links:

https://stackoverflow.com/questions/52012099/new-es6-class-instance-from-an-existing-object

And testing for an ES6 class:

```js
function isClass(func) {
    return typeof func === 'function'
        && /^class\s/.test(Function.prototype.toString.call(func));
}
```

* Consider adding `getController` for the root, to be able to get the controller function, and create aliases for it inside a module or elsewhere.

### Components Playground

* [Movable](http://plnkr.co/edit/3oG4d9QqBbZ55wirDAtK?p=preview)


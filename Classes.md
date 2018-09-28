This is a draft document for ES6 classes support that's currently under development, as an experiment
that's being developed in branch [class](https://github.com/vitaly-t/excellent/tree/class).

---

The required minimum for every controller class is as follows:

```js
class MyES6Controller extends EController {
    constructor() {
        super(arguments);
    }
}
```

A full class signature then can be like this:

```js
class MyES6Controller extends EController {
    constructor() {
        super(arguments);

        // - set up public properties and methods;
        // - modify HTML, via this.node, if needed
    }

    onInit() {
    }

    onReady() {
    }

    onDestroy() {
    }
}
```

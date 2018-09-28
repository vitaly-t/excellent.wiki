This is a draft document for ES6 classes support that's currently under development within branch [class](https://github.com/vitaly-t/excellent/tree/class). See also [#23](https://github.com/vitaly-t/excellent/issues/23).
Please note that something may still change before this feature is released.

---

The required minimum for every controller class is as follows:

```js
class MyES6Controller extends EController {
    constructor() {
        super(arguments);
    }
}
```

Class `EController` is exposed globally, but you can locally re-declare it in one of the two ways:

* `var EController;`
* `const EController = window.EController;`

A full class signature then can look like this:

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

And then passing in such class into [addController] will just work:

```js
app.addController('ctrlName', MyES6Controller);
```

The same goes for [Modules], i.e. any controller inside a module can be an ES6 class.

[addController]:https://vitaly-t.github.io/excellent/ERoot.html#addController
[Modules]:https://github.com/vitaly-t/excellent/wiki/Modules


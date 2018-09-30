Version 1.6.0 of the library added support of ES6 classes as controllers.

---

The required minimum for every controller class is as follows:

```js
class MyController extends EController {
}
```

The library exposes class `EController` globally, via the `window` object.

And a full class signature can look like this:

```js
class MyController extends EController {
    constructor(name, node) {
        // must pass on these exact parameters when using a constructor,
        // or else an error about invalid construction will be thrown:
        super(name, node);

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
app.addController('ctrlName', MyController);
```

The same goes for [Modules], i.e. any controller inside a module can be an ES6 class.

See API:
* [addController]
* [addModule]

[addController]:https://vitaly-t.github.io/excellent/ERoot.html#addController
[addModule]:https://vitaly-t.github.io/excellent/ERoot.html#addModule
[Modules]:https://github.com/vitaly-t/excellent/wiki/Modules


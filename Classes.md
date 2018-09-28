This is a draft document for ES6 classes support that's currently under development, as an experiment.

In order to use ES6 classes as controllers, you would need to add class `EController` to your code:

```js
class EController {
    constructor(arg) {
        this.name = arg[0];
        this.node = arg[1];
    }
}
```

And then the required minimum for every controller class is as follows:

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

    onInit(ctrl) {
    }

    onReady(ctrl) {
    }

    onDestroy(ctrl) {
    }
}
```

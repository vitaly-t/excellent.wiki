- [Integration](#integration)
- [Strictly-Typed Services](#strictly-typed-services)
- [Strictly-Typed Controllers](#strictly-typed-controllers)

### Adding this library into your TypeScript project.

This library is distributed with its own TypeScript declarations in file [./src/excellent.d.ts](https://github.com/vitaly-t/excellent/blob/master/src/excellent.d.ts).

Although the approach described here may be not optimal, but it is very simple, with no configuration (does not require `tsconfig.json` at all), and it works well. And if you know a better way, then please let me know.

And if you have to use `tsconfig.json` for something else, then in case it stops this library from working correctly, you will need to provide the following configuration options:

```json
{
  "compilerOptions": {
    "module": "commonjs",
    "target": "es5"
  }
}
```

_Tested with TypeScript v3.0.1_

### Integration

Add `Excellent.js` to your project as a dependency and install it:

```
$ npm install excellent.js
```

The TypeScript declarations will be picked up automatically, so you can start writing code like this:

```ts
import {ERoot, EController} from 'excellent.js';

// declaring the library's root name here, which also can be
// an alternative name, if you are using e-root attribute:
declare const excellent: ERoot;

excellent.addController('myController', (ctrl: EController) => {
    ctrl.node.innerHTML = 'Hello World!';
});
```

If, for example, you name such file `excellent_code.ts`, then you can include it into HTML like this:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script src="../node_modules/excellent.js/src/excellent.min.js"></script>
    <script>
        var exports = {}; // to fix issue with the global exports variable
    </script>
    <!-- Here we include all our transpiled files: -->
    <script src="./excellent_code.js"></script>
</head>
<body>
    <div e-bind="myController">
    </div>
</body>
</html>
```

Notice a bit of a hack with declaring the global `exports` variable. There must be a way to avoid it, but the author wasn't able to find it yet. If you know how to do it - please let me know.

### Strictly-Typed Services

Here's how you can make `services` namespace strictly-typed:

```ts
import {ERoot, EController} from "excellent.js";

// We can optionally specify a namespace with our services:
declare const excellent: ERoot<MyServices>;

// Your namespace with all services:
interface MyServices {
    readonly news: NewsService;
    // plus any other services here...
}

// Implementing our services:
interface NewsService {
    getMessage(): string;
}

excellent.addService('news', (scope: NewsService) => {
    scope.getMessage = function () {
        return 'Hello World!'
    };
});

excellent.addController('first', (ctrl: EController) => {
    // now all our services are strictly-typed:
    const news: NewsService = excellent.services.news;
    ctrl.node.innerHTML = news.getMessage();
});
```

### Strictly-Typed Controllers

You can use strict types for controllers, and even export those for easier integration.

```js
interface MyController extends EController {
    // declaring public properties and methods;

    setMessage(msg: string);
}

app.addController('myController', (ctrl: MyController) => {
    // implementing public properties and methods,
    // as per interface MyController declaration;

    ctrl.setMessage = function (msg: string) {
        ctrl.node.innerHTML = msg;
    };
});
```

If you follow such pattern, then you can re-cast controllers at any point , and use the correct type:

```js
app.onReady = function () {
    const e = document.getElementById('someId');
    const c = <MyController>app.attach(e, 'last');
    c.setMessage('hello!');
};
```

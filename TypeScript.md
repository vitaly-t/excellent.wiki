## Adding this library into your TypeScript project.

- [Integration](#integration)
- [Strictly-Typed Services](#strictly-typed-services)
- [Strictly-Typed Controllers](#strictly-typed-controllers)

This library is distributed with its own TypeScript declarations in file [./src/excellent.d.ts](https://github.com/vitaly-t/excellent/blob/master/src/excellent.d.ts).

The integration approach can vary, depending on the transpilation mode - `amd/umd/require/system`, and your application structure, and therefore not detailed here, apart from the general steps.

All code has been tested with TypeScript v3.1.1

## Integration

Add `Excellent.js` to your project as a dependency, and install it:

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

## Strictly-Typed Services

Here's how you can make `services` namespace strictly-typed:

```ts
import {ERoot, EController} from 'excellent.js';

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

## Strictly-Typed Controllers

You can optionally use strict types for controllers also, using either ES5 or ES6 syntax.

### ES5 syntax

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

If you follow such pattern, then you can re-cast controllers at any point , and use the strict type:

```js
const e = document.getElementById('someId');
const c = <MyController>app.attach(e, 'last');
c.setMessage('hello!');
```

### ES6 syntax

For details on using native ES6 classes as controllers, see [Classes].

```js
class MyController extends EController {

    setMessage(msg: string) {
        this.node.innerHTML = msg;
    };

}

app.addController('myController', MyController);
```

Explicit controller usage example:

```js
const e = document.getElementById('someId');
const c = <MyController>app.attach(e, 'last');
c.setMessage('hello!');
```

[Classes]:https://github.com/vitaly-t/excellent/wiki/Classes


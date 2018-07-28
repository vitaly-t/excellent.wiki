# Installation

```
$ npm install excellent.js --save
```

The entire library is in file `src/excellent.js`. And if you install dependencies and run command `npm run build`, it will generate minified file `src/excellent.min.js` for your distribution.

# Usage

The example below creates a simple controller `warning` that statically changes colors.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My App</title>
    <script src="excellent.js"></script>
</head>
<body e-bind="warning">
    This text should be shown as white on red.
</body>
</html>

<script>

    excellent.addController('warning', function (/* self */) {
        this.onInit = function () {
            this.node.style.backgroundColor = 'red';
            this.node.style.color = 'white';
        };
    });

    excellent.onInit = function () {
        // all controllers have finished initialization
    };

</script>
```

See also: [Root Name](https://github.com/vitaly-t/excellent/wiki/Root-Name).


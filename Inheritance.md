A controller can inherit functionality of other controllers, thus extending them:

```js
excellent.addController('myController', function(/* ctrl */) {
    this.onInit = function() {
        var ext1 = this.extend('anotherController'); // this controller extends another controller
    };
});
```

A controller can extend any number of controllers this way, by calling `extend` multiple times.

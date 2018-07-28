A controller can inherit functionality of other controllers, to extend or override their functionality:

```js
excellent.addController('myController', function(/* ctrl */) {
    this.onInit = function() {
        var ext = this.extend('anotherController'); // extending another controller

        // ext = new controller created, or an existing one, if already listed
    };
});
```

A controller can extend any number of controllers this way, by calling `extend` multiple times.

This way you can also alias a list of controllers into a single controller name, for a shorter syntax.

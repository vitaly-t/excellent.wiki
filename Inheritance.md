A controller can inherit functionality of other controllers, thus extending them:

```js
excellent.addController('myController', function(/* ctrl */) {
    this.onInit = function() {
        var ext = this.extend('anotherController'); // extending another controller

        // ext = new controller created, or an existing one, if already listed
    };
});
```

A controller can extend any number of controllers this way, by calling `extend` multiple times.

This way you can even create a controller that serves simply as a short alias to a list of other
controllers.
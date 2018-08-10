What does make this library stand out in terms of performance? -

* [Direct References](#direct-references)
* [Direct Communications](#direct-communications)
* [Instant Global Search](#instant-global-search)
* [Optimized Bindings](#optimized-bindings)
* [The Bottom Line](#the-bottom-line)

### Direct References 

Rather than searching for elements in the DOM, this framework gives you controllers, each has property [node] -
the element represented by the controller. And when multiple controllers are assigned to the same element,
they are all listed within [node.controllers] object.

So, a controller never needs to search for its own element or for other controllers attached to the same element,
as they are always available directly.

### Direct Communications

In your app you have controllers communicating with each other directly. You would locate the controller you want,
using methods explained in the next section, and simply make the direct JavaScript call, as the controller type
is always known.

So, there is nothing heavy in between - no data watching, no parsing, no evaluation, it's just plain direct method call,
whether you are initializing the controller, or changing its state later.

### Instant Global Search

Most of the content in a web app is presented either by unique controllers, or unique groups of controllers. In those cases you can use global methods for searching a controller - [ERoot.find] and [ERoot.findOne]. Those methods use a
global _name-to-controller_ map, so they do not execute any search, they simply return instant result every time.

It is only when you specifically need to locate non-unique child controllers, that you would use methods [EController.find] and [EController.findOne]. And even though those do touch DOM, they only iterate through children
of the element attached to the controller, thus reducing the iteration.

### Optimized Bindings

Dynamic _element-to-controller_ binding, provided by methods [ERoot.bind] and [EController.bind] is optimized
to the maximum. It makes sure that in an app that spawns a lot of dynamic content, binding new controllers
will result in the absolute minimum of DOM usage. It protects against many concurrent requests to update bindings,
so they do not create unnecessary load on the browser.

### The Bottom Line

In the end of the day, you get to work with DOM directly, because this is what this framework embraces.
And when you generate a DOM content string, with controller references, put it into `innerHTML`,
and call [bind], you will get the fastest _element-to-controller_ binding possible.

And on the subject of rendering performance, it becomes irrelevant, as it is fully in your hands how you decide to feed HTML into the DOM, and what pre-processing, if any, you will choose to do.

[node]:https://vitaly-t.github.io/excellent/EController.html#node
[node.controllers]:https://vitaly-t.github.io/excellent/ControlledElement.html#controllers
[ERoot.find]:https://vitaly-t.github.io/excellent/ERoot.html#find
[ERoot.findOne]:https://vitaly-t.github.io/excellent/ERoot.html#findOne
[EController.find]:https://vitaly-t.github.io/excellent/EController.html#find
[EController.findOne]:https://vitaly-t.github.io/excellent/EController.html#findOne
[ERoot.bind]:https://vitaly-t.github.io/excellent/ERoot.html#bind
[EController.bind]:https://vitaly-t.github.io/excellent/EController.html#bind
[bind]:https://vitaly-t.github.io/excellent/EController.html#bind
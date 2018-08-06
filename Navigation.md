### Finding elements and controllers.

Since this library is all about direct DOM usage, you have all your standard search methods:

* Methods on the document level, like `document.querySelectorAll(selectors)`, etc.
* Methods on the element level inside controllers, via `this.node` property.

This library adds 4 methods to search specifically for controllers, which is what you will need
most of the time:

* [Root->find(ctrlName)](https://vitaly-t.github.io/excellent/ERoot.html#find)
* [Root->findOne(ctrlName)](https://vitaly-t.github.io/excellent/ERoot.html#findOne)
* [Controller->find(ctrlName)](https://vitaly-t.github.io/excellent/EController.html#find)
* [Controller->findOne(ctrlName)](https://vitaly-t.github.io/excellent/EController.html#findOne)

Each of the above methods will skip uninitialized controllers, so should be used after initialization.

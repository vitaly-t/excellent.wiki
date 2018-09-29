This document is not part of the official documentation. The author created it to list some possible to-do things, not to forget later.

---

* Consider integrating `MutationObserver` into tests, as suggested [here](https://github.com/thymikee/jest-preset-angular/issues/63).

* Consider adding support for ES6 classes for controllers. See #23

https://stackoverflow.com/questions/52012099/new-es6-class-instance-from-an-existing-object

Outstanding for this item in branch `class`:

* Use of `arguments`, which creates a mess, if derived from a class that derives from `EController`
* Use of `EController` - should it be inside the root namespace instead?
* Unclear TypeScript changes to be made

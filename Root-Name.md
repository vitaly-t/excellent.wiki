This library's root interface is exposed via global variable `excellent`, for which you can create
an alias, by adding attribute `e-root` to your `HTML` tag:

```html
<html e-root="alternativeName">
```

> :information_source: <i>For general compliance with `data-` attributes, you can also use `data-e-root`,
as a secondary syntax.

Then you can use `alternativeName` everywhere in your application, in addition to `excellent`.

**WARNING:** Within [Services] and [Modules] you should always use `excellent`, or else you will
make them non-reusable outside of your application.

[Modules]:https://github.com/vitaly-t/excellent/wiki/Modules
[Services]:https://github.com/vitaly-t/excellent/wiki/Services

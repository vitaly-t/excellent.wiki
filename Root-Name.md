The library's root interface is exposed via global variable `excellent`.

You cannot change it, as it will break the reusability of [Modules] and [Services].

However, within your app you can create an alias, by adding attribute `e-root` to the `HTML` tag:

```html
<html e-root="alternativeName">
```

Then you can use `alternativeName` everywhere in your application, in addition to `excellent`.

It is strongly advised however that you do not use the alternative name within [Services] or [Modules],
as it will make them non-reusable outside of your application.

[Modules]:https://github.com/vitaly-t/excellent/wiki/Modules
[Services]:https://github.com/vitaly-t/excellent/wiki/Services

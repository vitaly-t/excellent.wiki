# Installation

While the project is under development, there are no releases yet, so you can only clone it.

The infrastructure is also getting updated frequently, but the entire code is in `src\index.js`.

And if you want its minified version, you can install dependencies, and then run `npm run build`, which will create file `excellent.min.js` within the project's root.

Once the project reaches its release readiness, it will be installed as `npm i excellent.js`.

# Usage

You can simply follow the [Concept], adding controllers and element bindings, and that's it.

And if instead of `excellent` you prefer a different global name within your application,
you can add `e-root` attribute to your HTML tag with that alternative name:

```html
<html e-root="$">
```

[Concept]:https://github.com/vitaly-t/excellent/wiki/Concept

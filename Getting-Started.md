# Installation

While the project is under development, there are no releases yet, so you can only clone it.

The infrastructure is also getting updated frequently, but the entire code is in `src\index.js`.

And if you want its minified version, you can install dependencies, and then run `npm run build`, which will create file `excellent.min.js` within the project's root.

Once the project reaches its release readiness, it will be installed as `npm i excellent.js`.

# Usage

You just follow the [Concept], adding controllers and linking them to elements with `e-bind`, and that's it.

And if instead of `excellent` you prefer using a different global name, like `$` for example, you can add `e-root`
to your HTML tag with that:

```html
<html e-root="$">
```

[Concept]:https://github.com/vitaly-t/excellent/wiki/Concept

**Q:** What will happen if both `data-e-bind` and `e-bind` are set on the element?

**A:** Only `data-e-bind` will be used, as it is the proper HTML5-compliant name.

---

**Q:** Can I link an element to a controller(s) without using the bindings?

**A:** Certainly, using method [ERoot.attach], although it is primarily for integration.

---

**Q:** What happens when the same controller is referenced through inheritance / extension?

**A:** The extension engine makes sure that only a single instance of each controller is created.

[ERoot.attach]:https://vitaly-t.github.io/excellent/ERoot.html#attach

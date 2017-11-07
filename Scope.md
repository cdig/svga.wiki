<br>

#### THIS IS AN ARCHIVED REFERENCE FOR IVAN
You shouldn't need to read these docs or use this subsystem in your SVGAs.

---

<br>

The `Scope` function lets you manually create a new [Scope](Scopes) for an SVG element. This allows you to benefit from the Scope system without needing to define a [[Symbol]]. This is particularly useful for creating custom GUI elements, or other things that should live outside the main content of an SVGA.

Here's a simple example of creating a new element (using the [[SVG]] tools) and a Scope for that element.
```coffee
elm = SVG.create "g"
s = Scope elm

# Works well inline
s2 = Scope SVG.create "g"
```

The `Scope` function can take a few additional arguments.
```coffee
Scope elm, symbolFn, props
```
As you saw above, `elm` is an SVG element. It can be pulled straight from the DOM, or created by [[SVG]]. `symbolFn` is a function that takes an element and returns an object, which is then used as the basis for the scope object. When you define a symbol...
```coffee
Symbol "Name", [], (element)->
```
The function you provide is the `symbolFn` passed to `Scope`. Cool, eh?

The `props` currently supports two optional properties: `parent`, which is a scope to be used as the parent of our new scope, and `id`, which will be used as the instance name for this scope.

If you provide a `parent`, we'll use it. If you *don't* provide a parent, we'll crawl up the `parentNode`s of the element until we find one with a scope, and that will be the parent.

For more on how the `Scope` function works, read the [source code](https://github.com/cdig/svga/blob/v3/source/core/scope.coffee).
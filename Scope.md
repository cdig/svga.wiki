## Scope Basics

When writing the code for a Symbol, most (if not all) of the functions and properties go on the `scope`. Things that go on the scope are "public", in that they can be read, written, and run by other symbols. They are also "instance"-level, which means each instance of the symbol will have its own copy of the scope — changing a property on one instance will not affect any others.

For reference, here's a Symbol definition with comments about the scope:

```coffee
Take [], ()->
  activity.example = (svgElement)->

    # Every symbol must return a scope object.
    return scope =
      
      # Standard Practice: put scope properties first

      pos: 0                     # You can add as many properties as you want.
      defPos: 0                  # Remember to use colon, not equals.
      
      # Standard Practice: put the setup function above all other functions

      setup: ()->                # `setup` is a Hook Function provided by SVGA.
        scope.reset()            # It's safe to refer to stuff defined above AND below.
      
      # Standard Practice: other scope functions come after setup
      
      reset: ()->
        scope.setPos(scope.defPos)
      
      setPos: (value)->
        scope.pos = value        # This is how you update a scope property.
        for c in scope.children  # `children` is a Magic Property.
          c.update()             # Call update() on each child scope.
```

## Hook Functions
There are a few special names you can use when declaring a function on the scope. The SVG Activity framework will call these functions in particular circumstances, if they exist. We refer to these functions as "hooks" because they let you _attach_ some custom code to a particular part of the framework, kinda like the framework has little hooks that you can hang your code from. To use these hooks, just create a scope function with the correct name. See `setup: ()->` in the example above. All of these are optional — you don't need to use them unless you want to use them, haha!

| Name                 | What It Does |
|--------------------- |------------- |
| scope.setup          | Called when the animation is first being loaded. |
| scope.animateMode    | Called when the animation enters animateMode. |
| scope.schematicMode  | Called when the animation enters schematicMode. |


## Magic Properties
The `scope` includes a few properties automatically. We call them "magic" because they just _magically appear_ on the scope — you don't need to do anything to include them. Make sure you don't overwrite any of these with your own functions or properties, or something might break.

| Name                | What It Does |
|-------------------- |------------- |
| scope.children      | An array of scopes for all child symbols inside this symbol. |
| scope.element       | The SVG graphic for this symbol instance. |
| scope.root          | The root scope, from which all other scopes descend. |

The [defaultElement](SVG Symbol Definitions#defaultElement) symbol (which gets assigned to all graphics that otherwise wouldn't have a symbol) includes all of these.

## Global
One of the magic `scope` properties is `scope.global`. This property allows you to read and write values that track the global state of the animation.

| Name                       | What It Does |
|--------------------------- |------------- |
| scope.global.animateMode   | This variable stores whether the animation is in animateMode. You can change it by writing `scope.global.animateMode = false` or `scope.global.animateMode = true` at any time. |
| scope.global.schematicMode | This variable is the inverse of `scope.global.animateMode`. You can change it too. It will always be in sync with `scope.global.animateMode`. |

It is possible to add your own data to `scope.global`, but I recommend against it for the time being. If you'd like a place to put some data that is available globally, let me know and we'll figure out something good.

## Okay, but, why have scope at all?
In Flash, all of the functions and properties of a symbol lived on `this`. To set the position, you could write `this.x = 5`. But of course `this` was assumed, so you could just write `x = 5`. In SVGA, you've gotta write `scope.transform.x = 5`, which is pretty tiring.

Despite the verbosity, `scope` is actually a _super nice_ part of the design of SVG Activity. It gives us a ton of power, because it cleanly separates the SVG graphic and the code/data that controls it.

* The SVG file is a tree of nested graphical elements. There are "patterns" defined in `<defs>` and instances of those patterns created with `<use>`.
* The scope is a tree of nested data and behaviour. There are "patterns" defined in your Symbols, and instances of those patterns created by registerInstance.

See the structural similarity? We have two trees, that correspond to one another, but are separated based on their purpose. In Flash, we had one tree. The separation of the graphic tree and scope tree gives us control over the way we connect the two, and it lets us do some powerful things behind the scenes.

Now... there is also a `this` in JavaScript. It's _possible_ that we could use it to recreate the coding style we had in Flash while keeping the structural benefits of the scope system. I'm not yet sure whether this is the best way forward. For instance, it might be a good idea to separate the scope tree into two trees — one for data, one for functions. In that case, you wouldn't want to assign one of them to `this` because that'd leave the other tree out; and you wouldn't want to merge them all on `this`, because that'd defeat the point of having separate trees.

For the time being, we'll stick with scope as it is.
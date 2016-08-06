### Basic Explanation
A **Scope** is an object that represents a single instance of a [[Symbol]]. It contains functions and data, and is directly connected to a single graphic element in the SVG.

### How Scopes Are Created
Scopes are created from your Symbol code.

1. The browser loads your SVGA.
2. Each Symbol's code says, [*I should be paired up with SVG elements named [a,b,c].*](Symbol#Create)
3. The SVGA system scans the SVG file.
4. For every element, SVGA looks at the `id` to see if there is a Symbol that has requested to be paired up with it. If not, it'll use a default symbol that doesn't do anything.
5. SVGA will run the matching Symbol code once per element, which creates a new Scope object.
6. The SVG element and new Scope object are linked together.
7. After all the Scopes have been created, SVGA will run all the Scope setup functions. More on that below.
8. The beatings continue until morale.... I mean, the SVGA is ready to go!

For reference, here's a Symbol definition with quick comments about the Scope. Detailed reference to follow.

```coffee
Take ["Symbol"], (Symbol)->
  Symbol "SymbolName", ["elementID", "otherElementID"], (element)->
    
    # Every symbol must return a scope object.
    return scope =
      
      # Standard Practice: put scope properties first

      pos: 0                     # You can add as many properties as you want.
      defPos: 0                  # Remember to use colon, not equals.
      
      # Standard Practice: put the setup function above all other functions

      setup: ()->                # `setup` is a Hook Function provided by SVGA.
        @reset()                 # It's safe to refer to stuff defined above AND below.
      
      # Standard Practice: other scope functions come after setup
      
      reset: ()->
        @setPos @defPos
      
      setPos: (value)->
        @pos = value             # This is how you update a scope property.
        for c in @children       # `children` is a Magic Property.
          c.update()             # Call update() on each child scope.
```


<br>
# Hook Functions
There are a few special names you can use when declaring a function on the scope. The SVG Activity framework will call these functions in particular circumstances, if they exist. We refer to these functions as "hooks" because they let you _attach_ some custom code to a particular part of the framework, kinda like the framework has little hooks that you can hang your code from. To use these hooks, just create a scope function with the correct name. See `setup: ()->` in the example above. All of these are optional — you don't need to use them unless you want to use them.

| Name | What It Does |
|------- |------- |
| [animate](#animate) | Called every frame while the SVGA is in animateMode. |
| animateMode | Called once when the animation enters animateMode. |
| schematicMode | Called once when the animation enters schematicMode. |
| [setup](#setup) | Called once when the animation is first being initialized. |
| [tick](#tick) | Called every frame, with options to turn it off and on. |


### Animate
```coffee
animate: (time, dt)->
```
Called every frame while the SVGA is in animateMode. The function will be given 2 arguments: The time in seconds since the SVGA entered animateMode, and the dt (delta time) since the previous frame. You can use these arguments to do time-based animation, as opposed to frame-based animation.

For a more advanced note about `animate`, see the subsection below named [[Don't Try This At Home]], since it applies to both `animate` and `tick`.

### Setup
```coffee
setup: ()->
```
Children will be setup before their parents. Therefore, it's safe to refer to your children, but not your parents.


### Tick
```coffee
tick: (time, dt)->
```
Called every frame. The function will be given 2 arguments: The time in seconds since the SVGA entered animateMode, and the dt (delta time) since the previous frame. You can use these arguments to do time-based animation, as opposed to frame-based animation.

You can manually turn the tick on and off.
```coffee
tick: (time, dt)-> ...

myOtherFunction: ()->
  # The tick function will no longer be called each frame.
  @tick.stop()

  # The tick function will start being called again.
  # Does not reset the `time` value.
  @tick.start()

  # Reset the `time` value to 0.
  @tick.restart()

  # Toggle the tick function on/off.
  # Does not reset the `time` value.
  @tick.toggle()
```

#### Don't Try This At Home
You should not call the tick function yourself — doing so will produce an error. If you'd like to have a function that is sometimes called by tick, but sometimes called manually, extract that into a separate function:
```coffee
tick: ()-> @update()
update: ()-> ...
```
In this example, the `update` function will be called every frame (unless you run `@tick.stop()`), but you can also call `@update()` yourself elsewhere in the code. Be careful, as this can lead to performance problems if you (eg) accidentally call the update() function redundantly each frame:
```
# Parent Scope
tick: ()-> @child0.update()

# Child Scope
tick: ()-> @update()
update: ()-> ... # This code will run twice per frame!
```

<br>
# Magic Properties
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


<br>
# DOM
Scope instances will add a special attribute to their corresponding DOM element, to ease development. Open your web inspector, and have a look at the Elements tab. Expand the `<object>`, the nested `#document`, and voila, you should see a lot of this:

```html
<g x-name="Ins" x-symbol="Sym" ...>
```

This tells you that the element is an instance of the symbol `Sym` with the instance name `Ins`. This makes it easy to figure out the name of a dynamically generated scope.

```html
<g x-name="Child2" x-symbol ...>
```

So if you want to refer to that element (say, to make it a [pilot line](Symbol#hydraulicline)), you now know what name to use.
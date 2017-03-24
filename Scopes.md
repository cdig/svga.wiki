*The second argument is its description, and after that is a very old town full of witch legends.* <br> - [The Doom that Came to Puppet](http://thedoomthatcametopuppet.tumblr.com)

<br>

# Basic Explanation
A **Scope** is an object that represents a single instance of a [Symbol](Symbols). It contains functions and data, and is directly connected to a single graphic element in the SVG.

For reference, here's a [Symbol](Symbols) definition with quick comments about the Scope. Detailed reference to follow.

```coffee
Take ["Symbol"], (Symbol)->
  Symbol "SymbolName", ["elementID", "otherElementID"], (element)->
    
    # Every symbol must return a scope object.
    return scope =
      
      # Standard Practice: properties at the top, functions down below

      pos: 0                     # You can add as many properties as you want.
      defPos: 0                  # Remember to use colon, not equals.
      
      # Standard Practice: the setup function comes before other functions

      setup: ()->                # `setup` is a Hook Function provided by SVGA.
        @reset()                 # It's safe to refer to stuff defined above AND below.
      
      reset: ()->
        @setPos @defPos
      
      setPos: (value)->
        @pos = value             # This is how you update a scope property.
        for c in @children       # `children` is a Magic Property.
          c.update()             # Call update() on each child scope.
```


<br>

# Hook Functions
There are a few special names you can use when declaring a function on the scope. The SVG Activity framework will call these functions in particular circumstances, if they exist. We refer to these functions as "hooks" because they let you _attach_ some custom code to a particular part of the framework, kinda like the framework has little hooks that you can hang your code from. To use these hooks, just create a scope function with the correct name. See `setup: ()->` in the example above. All of these are totally optional — you don't need to use any of them.

| Name | What It Does |
|------- |------- |
| [animate](#animate) | Called every frame while the SVGA is in animateMode. |
| animateMode | Called once when the animation enters animateMode. |
| schematicMode | Called once when the animation enters schematicMode. |
| [setup](#setup) | Called once when the animation is first being initialized. |
| [tick](#tick) | Called every frame, with options to turn it off and on. |

<br>

### @animate
```coffee
animate: (time, dt)->
```
Called every frame while the SVGA is in animateMode. The function will be given 2 arguments: The time in seconds since the SVGA entered animateMode, and the dt (delta time) since the previous frame. You can use these arguments to do time-based animation, as opposed to frame-based animation.

For a more advanced note about `animate`, see the subsection below named [Don't Try This At Home](#Don-t-Try-This-At-Home), since it applies to both `animate` and `tick`.

<br>

### @setup
```coffee
setup: ()->
```
Children will be setup before their parents. Therefore, it's safe to refer to your children, but not your parents.

<br>

### @tick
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
You should not call the tick (or animate) function yourself — doing so will produce an error. If you'd like to have a function that is sometimes called by every frame, but sometimes called manually, extract that into a separate function:
```coffee
tick: ()-> @update()
update: ()-> ...
```
In this example, the `update` function will be called every frame (unless you run `@tick.stop()`), but you can also call `@update()` yourself elsewhere in the code. Be careful, as this can lead to performance problems if you (eg) accidentally call the update() function redundantly:
```
# Parent Scope
tick: ()-> @child0.update()

# Child Scope
tick: ()-> @update()
update: ()-> ... # This code will run twice per frame! Very bad.
```

<br>

# Magic Properties
The scope includes a few properties automatically. We call them "magic" because they just _magically appear_ on the scope — you don't need to do anything to include them.

We'll look at them in two groups.

<br>

## Scene Graph Properties
These deal with a Scope's place in your scene graph (that is, the hierarchy of scopes that mirrors the hierarchy of elements in your SVG).

| Name | What It Does |
|--------- |------------- |
| [@children](#children) | An array of child scopes. It might be empty, but never null. |
| [@element](#element) | The SVG graphic element corresponding to this scope. Useful for debugging. |
| [@id](#id) | This is the instance name of the scope. Useful for debugging. |
| [@parent](#parent) | The parent of this scope, if it has one. Null if it doesn't. |
| [@root](#root) | The root scope, from which all* other scopes descend. |

**Well, most. There are exceptions, but you won't encounter them until you get into some more [advanced topics](#Okay-but-why-have-Scope-at-all?).*

### Child IDs
In addition to the above scene graph properties, a scope property will be added with the name (aka [id](#id)) of each child scope, so you can access it directly from the parent. This mirrors the behaviour in Flash for accessing child symbols using their instance name.

In this example, we're accessing two child scopes by name, and then setting the `x` on those scopes.
```coffee
@leftSpring.x = 0
@rightSpring.x = 100
```

<br>

## Effect Properties
These properties add all the behaviour that makes scopes useful. These are the properties you'll use to manipulate your SVG graphics and produce animation.

| Name | Type | Quick Description (if it isn't obvious) |
|----------|-----|--------------|
| [@align](#align) | Value | Text alignment for the .text property |
| [@alpha](#alpha) | Value | Transparency |
| [@dash](#dash) | Function | Sets the dash pattern of lines |
| [@debug](#debug) | Value | A selection of debug tools |
| [@fill](#fill) | Value | Solid color |
| [@hide](#hide) | Function | Run a fade-out animation |
| [@initialHeight](#initialheight) | Value | The height of the element when the animation started |
| [@initialWidth](#initialwidth) | Value | The width of the element when the animation started |
| [@linearGradient](#lineargradient) | Function | Set a linear gradient fill |
| [@pressure](#pressure) | Value | Set the color using standard pressure numbers |
| [@radialGradient](#radialgradient) | Function | Set a circular gradient fill |
| [@rotation](#rotation) | Value | The angle of rotation in degrees |
| [@scale](#scale) | Value | Set scaleX and scaleY to the same value |
| [@scaleX](#scalex) | Value | Horizontal scale in the local space |
| [@scaleY](#scaley) | Value | Vertical scale in the local space |
| [@show](#show) | Function | Run a fade-in animation |
| [@stroke](#stroke) | Value | Line color |
| [@text](#text) | Value | Set the textContent of a child `<text>` or `<tspan>` element. |
| [@x](#x) | Value | Horizontal position in the parent space |
| [@y](#y) | Value | Vertical position in the parent space |

If a property is a Value type, you'll set it with `=`. If a property is a Function type, you'll call it (or access a sub-property). See the examples for more examples and usage info.

<br>

## Property Details

<br>

### @align
This property lets you set text alignment, like so: `@align = "center"`. Valid values are `"left"`, `"center"`, and `"right"`. Like the [text](#text) property, this only works if the current element contains a `<text>` or `<tspan>`.

<br>

### @alpha
You can use numbers: `@alpha = 0.5`. You can use booleans: `@alpha = false` is the same as `@alpha = 0`, and `@alpha = true` is the same as `@alpha = 1`. When you read the value, it'll always be a number, but because of [truthy](https://developer.mozilla.org/en-US/docs/Glossary/Truthy)/[falsy](https://developer.mozilla.org/en-US/docs/Glossary/Falsy) this is probably fine for all common use cases (eg: you can say `if @alpha`, you don't need to say `if @alpha > 0`). When the alpha value is 0, the element will be automatically removed from the DOM, and then reinserted when the value is non-zero. This *probably* has a net-positive effect on performance (it depends how often you're doing it, since there's a small cost each time).

<br>

### @children
An array of child scopes inside the current scope. You shouldn't ever make changes to this array, but it's fine to loop over it and do something with each child.

```coffee
# Move all the children to x=0
for child in @children
  child.x = 0
```

<br>

### @dash
The `dash` function sets a dashed pattern on any lines in this scope.
```coffee
@dash.pilot() # Set a pilot line pattern
@dash.manifold() # Set a manifold line pattern
@dash "3 4 5 6" # Set a custom dash pattern
```

<br>

### @debug
A collection of tools that is useful for debugging symbols. Currently there's just `point`, but we'll have more tools here in the future.

#### @debug.point
Creates a child element that is useful for figuring out position, scale, and rotation.
```coffee
p = @debug.point() # Creates a simple debug point
p.x = 50 # Points can be moved, rotated, and scaled

q = @debug.point "#FF0" # Creates a debug point with a yellow center
r = @debug.point "#0FF" # Colored points are useful when tracking several values at once
```
The point is created as a child of the current scope. Thus, creating a simple debug point is a great way to see where your origin point is at runtime. When you move, scale, and rotate your scope, the point transforms with it (because it's a child). Make as many points as you need, give them colors to tell them apart, and move them around as needed.

<br>

### @element
A reference to the SVG DOM element that this scope was matched/created with. It's highly recommended that you *never* do anything using this property, since reading or writing the DOM is a major source of cross-browser and performance problems. If you have a situation where you need direct access to the element for a scope, talk to Ivan and he'll point you to the right tool to use or, if you need to do something especially crazy, get you started with the [advanced tools](SVG).

<br>

### @fill
Set/get the fill color. Be sure to take heed of the [HydraulicLine Warning](#hydraulicline-warning).
```coffee
@fill = "#F00"
```

<br>

### @hide
```coffee
@hide 1
```
`@hide` is a function that runs a fade-out animation on the element, taking it from the current alpha down to 0. The default duration is 1 second, but a custom duration can be given as an argument.

<br>

### @id
A cleaned-up version of the instance name, or a dynamically generated name if this element wasn't given an instance name in Flash. If two (or more) siblings have the same instance name, we'll add an incrementing number to the end of the ID, so that each sibling has its own ID.
```coffee
console.log @id
```
The [DOM `SCOPE` attribute](#dom) is the ID, making it easy to tell which scope corresponds with which element.


<br>

### @initialHeight
See initialWidth:

<br>

### @initialWidth
This gives you the width of the element, as it was when the animation first started. Unlike the `width` value in Flash, the `initialWidth` value is not updated as you transform the element and its children.
```coffee
console.log @initialWidth
console.log @initialHeight
@scaleX = 2
console.log @initialWidth # Same as before
```
The reason that this value is not updated is that computing the size of an element requires either reading from the DOM (which is slow) or doing matrix math (which is hard).

<br>

### @linearGradient
Sets the fill color to a linear gradient. In the simplest form, you call it as a function, giving it an angle of rotation and a list of colors to use as stops.
```coffee
@linearGradient 0, "red", "green"
```
You can also use hydraulic pressure values, and they'll automatically be converted to the right color.
```
@chokeSection.linearGradient 0, @pilotLeft.pressure, @chokeB2.pressure
```
The colors will be evenly spaced, so if you use three colors there will be one at the start, one in the middle, and one at the end. You can use any valid CSS2 colors.
```coffee
@linearGradient 90, "#F00", "teal", "rgb(200,100,0)", @suctionLine.pressure
```
CSS3 colors won't work, sadly — that includes rgba and hsl.

More about that angle of rotation...
```coffee
@linearGradient 90, "red", "orange", "yellow"
```
0 makes a horizontal gradient, 90 makes a vertical gradient. You can use any value in between 0 and 90. Sure, you could also use values above 90 or below 0, but the behaviour is unusual.

You generally don't have any control over the size and position of the gradient. It is stretched across the entirety of the element. So however big your element is.. that's how big the gradient will be. (Though legend tells of a secret way to manually control the size and position...)

#### Gotchas
If you put a gradient on an element, and the element disappears, it might be because the element had 0 width or 0 height (eg: a perfectly vertical or horizontal line). If this happens, you'll need to get Ivan's help. There's totally a workaround for this, but it's a bit complicated.

<br>

### @parent
The parent scope contains this scope as a child. Be careful using @parent, since parents are initialized after children. Thus, using @parent inside the setup hook function is probably dangerous. In normal situations (see note under [@root](#-root)), if you call @parent.parent.parent.parent... eventually you'll reach the @root. @root.parent is null, so be careful.

```coffee
@x = @defPos + @parent.spacing
```

<br>

### @pressure
Set the fill or stroke color (depending on the Symbol) based on a standard [[Pressure]] number. When read, gives the most recently used pressure value.

```coffee
@pressure = Pressure.min
```

#### HydraulicLine Warning
Warning: Setting @stroke or @fill on a HydraulicLine will break @pressure. This is because @pressure has to do some fancy crap to make both connection nodes (which are fills) and the lines themselves (which are strokes) work properly.

<br>

### @radialGradient
Set the fill color to a radial gradient. In the simplest form, you call it as a function, giving it a list of colors to use as stops.
```coffee
@radialGradient "red", "green"
```
You can also use hydraulic pressure values, and they'll automatically be converted to colors.
```
@chokeSection.radialGradient @pilotLeft.pressure, @chokeB2.pressure
```

The colors will be evenly spaced and follow a center-to-outside order, so if you use three colors there will be one in the center, one in between, and one at the outside edge.
```coffee
@radialGradient "#F00", "rgb(200,100,0)", @pumpLine.pressure
```
You can use any valid CSS2 colors. CSS3 colors won't work, sadly — that includes rgba and hsl.

You can also add a radius.
```coffee
@radialGradient r: 0.5, "red", "orange", "yellow"
```
The default radius is 0.5, which makes the gradient just large enough to fill the bounding box of the element. The gradient is stretched to evenly cover the element, so if your element is rectangular then the gradient will be an oval.

In the next more-advanced form, you specify both the radius and position of the gradient.
```coffee
@radialGradient r: 0.5, cx: 0, cy: 0.5, "red", "orange", "yellow"
```
In this form, you add three properties to the start of the function call: `r`, `cx` and `cy`. The default value for each is 0.5. `r` is the radius value as described above. `cx` and `cy` set the center position for the gradient. Values range from 0 to 1 (since gradient positions/sizes are normalized to the size of the element), but you might be able to specify values outside that range for extra weird effects.

#### Gotchas
If you put a gradient on an element, and the element disappears, it might be because the element had 0 width or 0 height (eg: a perfectly vertical or horizontal line). If this happens, you'll need to get Ivan's help. There's totally a workaround for this, but it's a bit complicated.

#### Advanced
The radial gradient isn't actually a oval — it's a conic (remember high school math?) — and there are additional properties you can set to manipulate the angle of the cone as it intersects with the plane of your element, creating parabolic gradients of varying steepness. This is super advanced, and if you want to do this you should talk to Ivan, but it's totally possible just by specifying the right properties when calling the radialGradient function.

<br>

### @root
The very top of the scope tree. Corresponds to the `#root` element (advanced note: this is not the same as `document.rootElement`). All scopes generated from the Flash-exported SVG file will have a reference to this root scope. Scopes created in other places (eg: GUI, dynamic drawings) might have a null root property, depending.

```coffee
@drain() if @root.draining
```

<br>
### @rotation
Set/get the element's angle of rotation in degrees.

```coffee
@rotation = 45
```

<br>

### @scale
Sets the value for both scaleX and scaleY to the given value. When read, gives the average of scaleX and scaleY.

```coffee
@scale = 0.5
```

<br>

### @scaleX
Horizontal scale. Scaling is *local* to the coordinate space of the element, so if you rotate the element, the scale direction will rotate as well.
```coffee
@scaleX = 2
```

<br>

### @scaleY
Vertical scale. Scaling is *local* to the coordinate space of the element, so if you rotate the element, the scale direction will rotate as well.
```coffee
@scaleY = 1/@scaleX # Squash & stretch anyone?
```

<br>

### @show
```coffee
@show 1
```
`@show` is a function that runs a fade-in animation on the element, taking it from the current alpha up to 1. The default duration is 1 second, but a custom duration can be given as an argument.

<br>

### @stroke
Set/get the fill color. Be sure to take heed of the [HydraulicLine Warning](#hydraulicline-warning).
```coffee
@stroke = "#FFF"
```

<br>

### @text
If this scope's element contains a `<text>` or `<tspan>` element, this property will let you set the text content of that element. Just place some text inside the text field before exporting the SVG.
```coffee
@text = "I am Excellent!"
```

See also: [align](#align)

<br>

### @x
Horizontal position of the element within the *parent's* coordinate space. Note the difference between this and the scale properties, which work on the *local* coordinate space. The difference being that scale is affected by the element's rotation, position is not.
```coffee
@x = 10
```

<br>

### @y
Vertical position of the element within the *parent's* coordinate space. Note the difference between this and the scale properties, which work on the *local* coordinate space. The difference being that scale is affected by the element's rotation, position is not.
```coffee
@y += @speed
```

<br>

# Default Scope
When an element in your SVG doesn't match any Symbol, it'll be given a **Default Scope** and a default instance name, something like `"child0"`. A Default Scope acts just like any other scope.
```coffee
@child0.x = 20
@child1.fill = "red"
```

<br>

# DOM
Scope instances will add one or two special attributes to their element, to make it easier to figure out where they are in the running SVG. Open the Web Inspector, and have a look at the Elements tab. Expand the `<object>`, the nested `#document`, the `<svg>`, and voila, you should see a lot of this:

```html
<g SCOPE="myInstance" SYMBOL="MySymbol" ...>
```

This tells you that the element is an instance of the Symbol `MySymbol` with the instance name `myInstance`. This makes it easy to figure out the name of Default Scopes.

```html
<g SCOPE="child2" ...>
```

This element didn't match any Symbol, so it received a [Default Scope](#Default-Scope) with a default child name, and no `SYMBOL` attribute. So if you want to refer to that element (say, to make it a [pilot line](Symbols#hydraulicline)), you know what name to use: "child2".

Note that these attributes only exist in development, and they don't show up in IE (*of course*). Don't write any code that depends on them.

<br>

# Okay, but, why have Scope at all?
The concept a Scope object gives us a ton of power, because it cleanly separates the SVG graphic and the code/data that controls it. In Flash, the graphics and code were very tightly connected in a 1-to-1 relationship. This made it impossible to do some of the super-advanced things that SVGA now does.

#### Two Trees
The SVG file is a tree of nested graphical elements. Scopes form a tree of nested data and behaviour. We have two trees, that loosely correspond to one another, but are separated based on their purpose. In Flash, we had one tree. The separation of the graphic tree and scope tree gives us control over the way we connect the two. The two trees don't have a 1-to-1 correspondence. Behind the scenes, SVGA can add gaps, duplicate nodes, or make other structural changes in one tree without affecting the other tree. Not possible in Flash.

#### A Tree of Lies, and A Tree of Pictures of Lies
The disconnect between Scope and the SVG graphic is what allowed for the huge performance improvements in v3. The SVGA system code sits in between the two trees, choosing when and what data should pass back and forth between them, so that they never quite know what the other one is doing. It's very much like the SVGA system is passing white lies between the two trees. It's pretty glorious, and a seamless 50x speed improvement is nothing to scoff at.
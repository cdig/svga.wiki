### SVGA v4.1 Developer Documentation

*This page is a technical reference for everything in SVGA. Do a "find on page" in your browser to quickly look things up. If something is missing, let me know! You can ignore the "Archived" stuff in the sidebar — that's just historical reference to help me debug.*

<br>

> **[Known Issues](#known-issues)**
> **[Recent Changes](#recent-changes)**

<br>

* [Project Structure](#project-structure)
* [config.coffee](#configcoffee)
  * [Custom Config with `Mode`](#custom-config-with-mode)
* [Symbols](#symbols)
  * [Built-in Symbols](#built-in-symbols)
* [Scopes](#scopes)
  * [Events](#events)
  * [Scene Graph Properties](#scene-graph-properties)
  * [Effect Properties](#effect-properties)
  * See also: a handy list of properties just under this table of contents
* [Controls](#controls)
  * [Button](#button)
  * [Label](#label)
  * [Popover](#popover)
  * [Push Button](#push-button)
  * [Selector](#selector)
  * [Slider](#slider)
  * [Switch](#switch)
* [Tools](#tools)
  * [Convert](#convert)
  * [Ease](#ease)
  * [Flow Arrows](#flow-arrows)
  * [Highlight](#highlight)
  * [HUD](#hud)
  * [Pressure](#pressure-2)
* [Dynamic Drawing](#dynamic-drawing)
* [Chains](#chains)
* [Deployment Requirements](#deployment-requirements)
* [Restrictions on Touch Input](#restrictions-on-touch-input)
* [Performance Tips](#performance-tips)
* [CoffeeScript Tips](#coffeescript-tips)

#### Scope Properties
* [@align](#align)
* [@alpha](#alpha)
* [@children](#children)
* [@dash](#dash)
* [@debug](#debug)
* [@element](#element)
* [@fill](#fill)
* [@hide](#hide)
* [@id](#id)
* [@initialHeight](#initialheight)
* [@initialWidth](#initialwidth)
* [@linearGradient](#lineargradient)
* [@ms](#ms)
* [@parent](#parent)
* [@pointerEvents](#pointerevents)
* [@pressure](#pressure)
* [@radialGradient](#radialgradient)
* [@rawTick](#rawTick)
* [@root](#root)
* [@rotation](#rotation)
* [@scaleX](#scalex)
* [@scaleY](#scaley)
* [@scale](#scale)
* [@setup](#setup)
* [@show](#show)
* [@stroke](#stroke)
* [@strokeLinecap](#strokelinecap)
* [@strokeLinejoin](#strokelinejoin)
* [@strokeWidth](#strokewidth)
* [@text](#text)
* [@tick](#tick)
* [@warmup](#warmup)
* [@x](#x)
* [@y](#y)


<br><br>

# Project Structure
To get started with a new or existing SVGA, follow the [Content Lifecycle](https://github.com/cdig/docs/wiki/Content-Lifecycle) docs.

Inside your SVGA project folder, you'll find a bunch of different files and subfolders, depending on which `cdig` commands you've run. Here are the files and folders you'll be working with directly:

* The `source` folder is where you'll build your animation.
  * The only stuff that should go inside the `source` folder is stuff that's actually used by the SVGA.
  * Files like `my-symbol-OLD-VERSION.coffee` or `notes.txt` should be stored in the `resources` folder, not the `source` folder.
* The `resources` folder is where you'll put files that are related to the creation of your animation, but aren't actually used in the animation itself — FLAs, PSDs, notes, etc.

Here's a list of all the files & folders that might appear, with brief details about what they do:
```
your-project-folder
├─ cdig.json         # Metadata used by the cdig tool
├─ deploy            # Compiled files used to upload the animation to S3 & LBS
├─ node_modules      # Dependencies used to compile the animation
├─ package.json      # Metadata used to download node_modules
├─ public            # Compiled files used to develop & preview the animation
├─ resources         # Author files that aren't used in the animation
├─ source            # Author files that are compiled into the animation
│  ├─ config.coffee  # Default configuration settings for your animation
│  └─ symbol.coffee  # Starter symbol generated when creating a new animation
└─ yarn.lock         # Metadata used to download node_modules
```


<br><br>

# config.coffee

The [source/config.coffee](https://github.com/cdig/svga-starter/blob/v4-1/dist/source/config.coffee) file gives you high-level control over some of the systems in SVGA.

*Note: If you're embedding your SVGA into a cd-module, the `x-` attributes you add to your `<object>` tag override those specified in the config file. For more info about config when embedding, see the cd-module docs on [SVGA Configuration](https://github.com/cdig/cd-module/wiki#svga-configuration).*

Here are the properties you can configure:

#### background

Here are the two most common settings:
* `true` will show the Background slider in the settings panel, allowing the user to adjust the background color. The default will be a blue-tinted light grey, or whatever setting was last used on this computer.
* `false` will make the background solid white, which is useful for simple animations embedded into a cd-module.

These options are also available for special cases, but note that they don't work with the background-aware coloring of [BackgroundCover](#backgroundcover), [ManifoldBackground](#manifoldbackground), [labels](#labels), and [ColorContainer](#colorcontainer):
* `"none"` is a special string that should be used when you want to embed the SVGA as a layer over something else.
* You can also use a CSS color string, like `"#0063be"`.

#### settings
* `true` will show the settings button
* `false` will hide the settings button, which is desirable for simple animations embedded into a cd-module

#### nav
* `true` will allow the user to navigate the graphic using the mouse, keyboard, and touch.
* `false` disables navigation.
  * When embedded into a cd-module, this property is ignored and `false` is always used.

#### meta
The meta property contains two sub-properties, which together let you add metadata to be displayed in the settings panel. Both of these sub-properties are arrays of strings. The reason we use arrays is because SVG can't do text wrapping, so instead you get to specify how your text should wrap. Each string in the array is a new line of text. Here's what that looks like:

```coffee
  meta:
    title: ["This is my", "excellent animation!"]
    info: ["Ingredients: Food, Chemicals (Organic),", "Love, Sodium Benzoate"]
```

If it's easier for you to read, you can format it like this:

```coffee
  meta:
    title: [
      "This is my",
      "excellent animation!"
    ]
    info: [
      "Ingredients: Food, Chemicals (Organic),",
      "Love, Sodium Benzoate"
    ]
```

* `title` is the title of this animation.
* `info` is the any additional info you'd like to include, such as a drawing number for reference, or a revision date or number.

**A note about the title:** In the future titles will be set automatically by LBS, but for now you need to fill it in yourself. Use the same title that the Material will have on LBS — be consistent. Please refrain from putting title text inside your SVG graphic (eg: on the root).

#### controlPanel
You might see some `controlPanel` config options in older animations. These properties are no longer supported — they don't do anything, and you're safe to delete them.

#### noNavDbl
* `true` This disables the double-click to reset feature of Nav. It's useful in games like Tracer.
* `false`, or omitting this property, will enable double-click to reset.

#### enableInitialSize
The [@initialWidth](#initialWidth) and [@initialHeight](#initialHeight) properties are now deprecated. They have a massive performance cost, and are rarely used. Instead of using them, just hard-code the sizes of elements into your symbol code (which is what we all do normally anyway, it's fine). If you really need to use them, set `enableInitialSize: true` in your config.

<br>

## Custom Config with `Mode`
You can specify your own custom variables in the config file:

```coffee
quality: "superb"
```

To access them in your animation, add `Mode` to your Takes. Then, in your code you can say:

```coffee
customQuality = Mode.get "quality"
console.log customQuality # "superb"
```

You can use this to provide primitives (strings, numbers, booleans), or a nested object of primitives. Arrays aren't supported yet, but if you need them just ask.

You can also set these values in the HTML where your SVGA is loaded, using `x-` attributes:

```html
<object data="animations/my-svga.min.html" x-power-level="9001"></object>
```

 If you set a numeric value in the HTML, you'll need to do one extra step in your coffee — note the `+` operator in front of the call to `Mode`, which makes sure the result is a proper number value and not a string:

```coffee
powerLevel = +Mode.get "power-level"
```

In HTML, the naming convention for custom attributes is `x-lowercase-with-dashes`. You must have the `x-` prefix in your HTML, and you must _not_ have it in your coffee code when calling `Mode.get`.

When using `Mode.get`, the `x-` attrs in your `<object>` tag override any values in your config.coffee. If you ask for a value that doesn't match either source, the value will be `undefined`.


<br><br>

# Symbols

A **Symbol** is the code that specifies how a certain type of element in your scene should behave.

To create a new symbol from an empty template:

1. Create a new coffee file in your `source` folder.
1. Copy-paste the contents of the [default template symbol](https://github.com/cdig/svga-starter/blob/v4-1/dist/source/symbol.coffee).
1. Replace the `"SYMBOL_NAME"` string with the name of your symbol. It should be consistent with your coffee file name.

    * coffee file: `my-symbol.coffee`
    * symbol name: `"MySymbol"`

After the Symbol name, you'll see an array.
```coffee
Symbol "MySymbol", [], (element)->
```
Here's where you put your instance names. These are the IDs of elements in the SVG that should become instances of this symbol. Those IDs come from the instance names you added in Flash. Here's an example of a Cylinder symbol with two instances:
```coffee
Symbol "Cylinder", ["leftCylinder", "rightCylinder"], (element)->
```

If you have more than one graphic element with the same instance name in Flash, they'll all be matched to this Symbol.
(**Advanced:** If any of them are siblings, they'll be given slightly tweaked scope IDs so that they each have a unique ID within their parent.)

<br>

## Built-in Symbols
SVGA includes a few built-in symbols. These will be automatically paired up with elements in your SVG.

* [BackgroundCover](#backgroundcover)
* [ColorContainer](#colorcontainer)
* [HydraulicField](#hydraulicfield)
* [HydraulicLine](#hydraulicline)
* [Labels](#labels)
* [ManifoldBackground](#manifoldbackground)

...and finally there's the [Default Scope](#default-scope)

<br>

### BackgroundCover
This Symbol matches any elements with the `"BackgroundCover"` instance name.

It will automatically set their fill color to match the background, allowing them to be used like a mask.

Note that this will not work if the [background config option](#background) is set to `"none"` or a CSS color.

Known Issues:
* If there is a stroke inside the symbol around a cutout area, it will fill it in. Fills should only be used.


<br>

### ColorContainer
This Symbol matches any elements with the `"colorContainer"` instance name.

Similar to `labelsContainer`, it will dynamically change the fill and stroke color of everything inside the colorContainer based on the background color, to preserve contrast. But unlike `labelsContainer`, it doesn't get hidden when labels are turned off.

Note that this will not work if the [background config option](#background) is set to `"none"` or a CSS color.

<br>

### HydraulicField
This Symbol will automatically match any element with `"Field"` in the instance name.

HydraulicField instances start out with a default pressure of 0.

They're designed only with hydraulic stuff in mind. You can try using them with @voltage, but this is unsupported and there are known issues:
* [Highlight](#highlight) won't work correctly, and will reset to pure white when the hightlight ends.
* They will internally store values for both @voltage and @pressure, which might cause weirdness (unknown at time of writing).

<br>

### HydraulicLine
This Symbol will automatically match any element with `"Line"` in the instance name.

HydraulicLine instances start out with a default pressure of 0.

They were designed with hydraulic stuff in mind, and have been retrofitted to support @voltage. This seems to work okay in practice, and there are no currently known issues.

If the instance has a child named `dashed`, that child will automatically have [@dashed.dash.pilot()](#dash) applied to it.

#### HydraulicLine Warning
Setting [@stroke](#stroke) or [@fill](#fill) on a HydraulicLine will break [@pressure](#pressure). This is because @pressure has to do some fancy crap to make both connection nodes (which are fills) and the lines themselves (which are strokes) work properly.

<br>

### Labels
This Symbol will automatically match the element with the `"labelsContainer"` instance name, if it exists.

It adds behaviour to hide and show the labelsContainer when the Labels setting is turned on and off.

It will also dynamically change the fill and stroke color of everything inside the labelsContainer based on the background color, to preserve contrast.

Note that this will not work if the [background config option](#background) is set to `"none"` or a CSS color.

<br>

### ManifoldBackground
This Symbol matches any elements with the `"ManifoldBackground"` instance name.

It will automatically set their fill color to be slightly different from the background, allowing them to be used to differentiate the region inside a manifold from the region outside it.

Note that this will not work if the [background config option](#background) is set to `"none"` or a CSS color.

<br>

### Default Scope
When an element in your SVG doesn't match any of the above built-in symbols or any of the symbols you've defined, it'll be given a **Default Scope** and a default instance name, something like `"child0"`. A Default Scope acts just like any other scope.

```coffee
@child0.x = 20
@child1.fill = "red"
```


<br><br>

# Scopes

A **Scope** is an object that represents a single instance of a [Symbol](#symbols), tightly connected with a single graphic element in the SVG. It provides handy functions for manipulating the instance, and holds on to instance-specific data.

For reference, here's a Symbol definition with quick comments about the Scope.

```coffee
Take ["Symbol"], (Symbol)->
  Symbol "SymbolName", ["elementID", "otherElementID"], (element)->

    # Standard Practice: properties at the top, functions down below

    pos: 0       # You can add as many properties as you want.
    defPos: 0    # Remember to use colon, not equals.

    # Standard Practice: the setup function comes before other functions
    
    setup: ()->  # `setup` is an Event property
      @reset()   # It's safe to refer to scope properties & functions defined above AND below.
    
    reset: ()->
      @setPos @defPos
    
    setPos: (value)->
      @pos = value        # This is how you update a scope property.
      for c in @children  # `children` is a Scene Graph property
        c.update()        # Call update() on each child scope.
```

<br>

## Events
There are a few special property names you can use when declaring a function on the scope. The SVG Activity framework will call these functions in particular circumstances.

| Name | What It Does |
|--------- |------------- |
| [@setup](#setup) | Called once when the animation first opens. |
| [@ms](#ms) | Called 1000 times per second. |
| [@tick](#tick) | Called up to 60 times per second. |
| [@rawTick](#rawTick) | Called every frame. |

You should not call the event functions yourself — doing so will produce an error.

<br>

### @setup
Called once when the animation first opens.

```coffee
setup: ()->
  # My setup code
```

Children will be setup before their parents. Therefore, it's safe to refer to your children, but not your parents.

<br>

### @ms

Called 1000 times per second, regardless of frame rate.

```coffee
ms: (time, dt)->
  # My animation code
```

The function will be given 2 arguments: The time in seconds since the SVGA started running, and the dt (delta time) elapsed since the last time `ms` was called.

Since ms is called 1000 times per second, dt will always be exactly 0.001. There's not much benefit to using dt in new projects — it's provided mostly for backwards compatibility with existing simulations that need to be converted from `tick` to `ms`. So if you're not using dt or time, I would encourage you to make that more apparent by omitting them. This is the default for new simulations:

```coffee
ms: ()->
  # My animation code
```

Just like the old `tick` function, you can start and stop the `ms` function if needed:

```coffee
  # The ms function will no longer be called each frame.
  @ms.stop()

  # The ms function will start being called again.
  # Does not reset the `time` value.
  @ms.start()

  # Reset the `time` value to 0.
  @ms.restart()

  # Toggle the ms function on/off.
  # Does not reset the `time` value.
  @ms.toggle()
```

You can also manipulate the rate at which `ms` runs, slowing it down or speeding it up relative to the default _1000 times per second_:

```coffee
@ms.speed(0.5) # Will make ms run half as fast as normal

if @ms.speed() < 1
  # Do something only when ms is set to run slower than normal
```

Note that the speed is global — it affects all `ms` functions in your SVGA.

#### Debugging

Since `ms` runs absurdly fast, the ability to slow down the speed is invaluable for debugging. You can add some controls to make it easier to adjust the speed on the fly:

```coffee
setup: ()->
  # Put this in your setup block to add debug controls
  @debug.controls()
```

At the time of writing, there are two controls added by `@debug.controls()`. First, there's a slider to control the `ms` speed. The slider is logarithmic, so note that halfway on the slider does not mean half-speed. When the slider is all the way to the left, the simulation is stopped (but flow arrows will still move ever so slightly, to avoid a bug). Second, there's a button that lets you step forward 1 frame at a time (ie: if you click it 1000 times, you'll have advanced the animation by 1 second). The button is really only useful when you've dragged the speed slider all the way to the left to stop the simulation, so be sure to do that first.

Another way to tame the rapid execution speed of `ms` is to use the HUD instead of `console.log`, like so:

```coffee
ms: ()->

  # This will make way too much noise in the console
  # console.log @pumpLine.pressure
  
  # Instead, show a live-updating value in the top left corner of the SVGA
  HUD "Pump Line": @someLine.pressure
```

If you're using the `@debug.controls()` or the `@ms.speed()` function to slow down the speed, you can safely use console.log when the speed is sufficiently slow:

```coffee
ms: ()->
    
  if @ms.speed() <= 0.01 # up to 10 times per second, no faster
    console.log @someLine.pressure
```

#### Converting to `ms`

Here are a bunch of before & after examples to show how you can convert from `tick` to `ms`.

You'll see the numbers `60` and `1000` come up a lot, usually on either side of a `/` division. This is because the old frame rate was 60 frames per second, and the new frame rate is 1000 frames per second.

```coffee

# Example 1 — changing something without dt
tick: (time, dt)->
  @myThing.x += @thingSpeed

# Use 60/1000
ms: ()->
  @myThing.x += @thingSpeed * 60/1000



# Example 2 — changing something with dt
tick: (time, dt)->
  @myThing.x += @thingSpeed * dt

# Option 1: keep dt
ms: (time, dt)->
  @myThing.x += @thingSpeed * dt

# Option 2: remove dt
ms: ()->
  @myThing.x += @thingSpeed / 1000



# Example 3 — counting without dt
tick: (time, dt)->
  if @counter++ is @counterMax
    @counter = 0
  
# Option 1: scale the counter total
ms: ()->
  if @counter++ > @counterMax * 1000/60
    @counter = 0

# Option 2: scale the current count
ms: ()->
  if @counter++ * 60/1000 > @counterMax
    @counter = 0

# Note that we switched from using `is` (aka `==`) to using `>`. This is necessary.
# Also note that all three examples will _slightly_ change the timing of the counter.
# If you're depending on an _exact_ timing, ask Ivan for help with the conversion,
# or just stick with `tick` instead of converting this simulation to `ms`.



# Example 4 — counting with dt
tick: (time, dt)->
  if @counter += dt > @counterMax
    @counter = 0

# Option 1: keep dt
ms: (time, dt)->
  if @counter += dt > @counterMax
    @counter = 0
  
# Option 2: scale the counter total
ms: ()->
  if @counter++ > @counterMax / 1000
    @counter = 0

# Option 3: scale the current count
ms: ()->
  if @counter++ * 60 > @counterMax
    @counter = 0

```

Any animations that use `for` or `while` loops inside `ms` should probably be checked by Ivan. For instance, any mimics that use Ivan's physics code.

Also, any code that does dynamic drawing should be converted to use [@rawTick](#rawTick) (and dt) instead of `ms` — ask Ivan for help.

<br>

### @rawTick
Called every frame. This function should not be used, except when doing special dynamic drawing code written with Ivan's help.

```coffee
rawTick: (time, dt)->
  # Dynamic drawing code
```

<br>

### @tick
Called up to 60 times per second. Do not use tick anymore — use [@ms](#ms) instead.

```coffee
tick: (time, dt)->
  # Old animation code
```

<br>

## Scene Graph Properties
These properties deal with a Scope's place in your scene graph (that is, the hierarchy of parent & child scopes).

| Name | Description |
|--------- |------------- |
| [@children](#children) | An array of child scopes. It might be empty, but never null. |
| [@element](#element) | The SVG graphic element corresponding to this scope. Useful for debugging. |
| [@id](#id) | This is the instance name of the scope. Useful for debugging. |
| [@parent](#parent) | The parent of this scope, if it has one. Null if it doesn't. |
| [@root](#root) | The root scope, from which all your other scopes descend. |

#### Children By Name
Each scope also includes named access to each of its children.

In this example, we're accessing two child scopes by name, and then setting the `x` on those scopes.
```coffee
@leftSpring.x = 0
@rightSpring.x = 100
```

<br>

### @children
An array of child scopes inside the current scope. You shouldn't ever make changes to this array, but it's fine to loop over it and do something with each child.

```coffee
# Move all the children to the horizontal origin
for child in @children
  child.x = 0
```

<br>

### @element
A reference to the SVG DOM element that this scope was matched/created with. It's highly recommended that you *never* do anything using this property, since reading or writing the DOM is a major source of cross-browser and performance problems. If you have a situation where you need direct access to the element for a scope, talk to Ivan and he'll point you to the right tool to use.

<br>

### @id
A cleaned-up version of the instance name, or a dynamically generated name if this element wasn't given an instance name in Flash. If two (or more) siblings have the same instance name, we'll add an incrementing number to the end of the ID, so that each sibling has its own ID.

```coffee
console.log @id
```

The `SCOPE` attribute that shows up in the DOM (web inspector) in dev is this ID, making it easy to tell which scope corresponds with which element.

<br>

### @parent
The parent scope contains this scope as a child. Be careful using @parent, since parents are initialized after children. Thus, using @parent inside the [setup event function](#setup) is probably dangerous. In normal situations (see note under [@root](#root)), if you call @parent.parent.parent.parent... eventually you'll reach the @root. @root.parent is null, so be careful.

```coffee
@x = @defPos + @parent.spacing
```

<br>

### @root
The very top of the scope tree. Corresponds to the `#root` element (advanced note: this is not the same as `document.rootElement`). All scopes generated from the Flash-exported SVG file will have a reference to this root scope. Scopes created in other places (eg: GUI, dynamic drawings) might have a null root property, depending.

```coffee
@drain() if @root.draining
```

<br>

## Effect Properties
These are the properties you'll use to manipulate your SVG graphics and produce animation. If a property is a "Value" type, you'll set it with `=`. If a property is a "Function" type, you'll call it with `()`.

| Name | Type | Description |
|----------|-----|--------------|
| [@align](#align) | Value | Text alignment for the .text property |
| [@alpha](#alpha) | Value | Transparency |
| [@dash](#dash) | Function | Sets the dash pattern of lines |
| [@debug](#debug) | N/A | A selection of debug tools |
| [@fill](#fill) | Value | Solid color |
| [@hide](#hide) | Function | Run a fade-out animation |
| [@initialHeight](#initialheight) | Value | (DEPRECATED) The height of the element when the animation started |
| [@initialWidth](#initialwidth) | Value | (DEPRECATED) The width of the element when the animation started |
| [@linearGradient](#lineargradient) | Function | Set a linear gradient fill |
| [@pointerEvents](#pointerEvents) | Value | Should the element absorb mouse/touch input |
| [@pressure](#pressure) | Value | Set the color using standard pressure numbers |
| [@radialGradient](#radialgradient) | Function | Set a circular gradient fill |
| [@rotation](#rotation) | Value | The angle of rotation in degrees |
| [@scale](#scale) | Value | Set scaleX and scaleY to the same value |
| [@scaleX](#scalex) | Value | Horizontal scale in the local space |
| [@scaleY](#scaley) | Value | Vertical scale in the local space |
| [@show](#show) | Function | Run a fade-in animation |
| [@stroke](#stroke) | Value | Line color |
| [@strokeLinecap](#strokelinecap) | Value | Shape of line ends |
| [@strokeLinejoin](#strokelinejoin) | Value | Shape of line corners |
| [@strokeWidth](#strokewidth) | Value | Width of lines |
| [@text](#text) | Value | Set the text content of `<text>` or `<tspan>` |
| [@warmup](#warmup) | Function | Pre-simulate your ms function |
| [@x](#x) | Value | Horizontal position in the parent space |
| [@y](#y) | Value | Vertical position in the parent space |

<br>

### @align
This property lets you set text alignment, like so: `@align = "center"`. Valid values are `"left"`, `"center"`, and `"right"`. Like the [text](#text) property, this only works if the current element contains a `<text>` or `<tspan>`.

<br>

### @alpha
You can use numbers: `@alpha = 0.5`. You can use booleans: `@alpha = false` is the same as `@alpha = 0`, and `@alpha = true` is the same as `@alpha = 1`.

When you read the value, it'll always be a number, but because of [truthy](https://developer.mozilla.org/en-US/docs/Glossary/Truthy)/[falsy](https://developer.mozilla.org/en-US/docs/Glossary/Falsy) this is probably fine for all common use cases (eg: you can say `if @alpha`, you don't need to say `if @alpha > 0`).

<br>

### @dash
The `dash` function sets a dashed pattern on any lines in this scope.
```coffee
@dash "3 4 5 6" # Set a custom dash pattern
```

It also has a few built-in patterns:
```coffee
@dash.pilot() # Set a pilot line pattern
@dash.manifold() # Set a manifold line pattern
```

* Note, this only works on solid lines.
* If your line is inside a [HydraulicLine](#hydraulicline) symbol, and has the instance name `dashed`, it will automatically be given the pilot line dash pattern.
* To dash a line but exclude the hopovers (since dashed hopovers are hard to read), group the line excluding the hopovers, and then say `@line.child0.dash()`. (Sub the correct child value for child0. You can find this easily by inspecting the grouped line in the published SVGA.)

<br>

### @debug
A collection of tools that is useful for debugging symbols. Currently there's just `point`, but there might be more tools here in the future.

#### @debug.point
Creates a child visual marker element that is useful for figuring out position, scale, and rotation.
```coffee
p = @debug.point() # Creates a simple debug point
p.x = 50 # Points can be moved, rotated, and scaled

q = @debug.point "#FF0" # Creates a debug point with a yellow center
r = @debug.point "#0FF" # Colored points are useful when tracking several values at once
```
The point is created as a child of the current scope. Thus, creating a simple debug point is a great way to see where your origin point is. When you move, scale, and rotate your scope, the point transforms with it (because it's a child). Make as many points as you need, give them colors to tell them apart, and move them around as needed. Just don't be creating points in your ms/tick function, hey?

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

### @initialHeight
See initialWidth:

<br>

### @initialWidth

**DEPRECATED** — This feature has an excessive performance cost. It is no longer enabled by default in SVGA. To enable it, use the `enableInitialSize` config property, and talk to Ivan about the potential risks involved. Alternatively, you can just measure the size of elements in your drawing program, and hard-code those values into the symbol code. (That's what we all do anyway, so it's not a big deal.)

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
CSS3 colors won't work, sadly — that includes rgba and hsl.

More about that angle of rotation...
```coffee
@linearGradient 90, "red", "orange", "yellow"
```
0 makes a horizontal gradient, 90 makes a vertical gradient. You can use any value in between 0 and 90. Sure, you could also use values above 90 or below 0, but the behaviour is unusual.

You generally don't have any control over the size and position of the gradient. It is stretched across the entirety of the element. So however big your element is.. that's how big the gradient will be. (Though legend tells of a secret way to manually control the size and position...)

#### Gotchas
If you put a gradient on an element, and the element disappears, it might be because the element had 0 width or 0 height (eg: a perfectly vertical or horizontal line). If this happens, you'll need to get Ivan's help. There's totally a workaround for this, but it's a bit complicated.

<br>

### @pointerEvents
Set whether this scope element should accept mouse/touch input.

```coffee
@pointerEvents = false
```

By default, all elements receive pointer events.

The user's input will be *absorbed* by the topmost element that is tapped/clicked. So if you have an element that reacts to input (like a Highlight) behind some other element that doesn't, the inert foreground element will block pointer input from reaching the interactive background element. Turning pointer events off on the foreground element will allow all input to pass through to the background element.

You may also want to use this property to temporarily disable and then later enable interactivity on an element.

<br>

### @pressure
Set the fill or stroke color (depending on the Symbol) based on a standard [[Pressure]] number. When read, gives the most recently used pressure value.

```coffee
@pressure = Pressure.min
```

Take heed of the [HydraulicLine Warning](#hydraulicline-warning)

<br>

### @radialGradient
Set the fill color to a radial gradient. In the simplest form, you call it as a function, giving it a list of colors to use as stops.

```coffee
@radialGradient "red", "green"
```

You can also use hydraulic pressure values, and they'll automatically be converted to colors.

```coffee
@chokeSection.radialGradient @pilotLeft.pressure, @chokeB2.pressure
```

The colors will be evenly spaced and follow a center-to-outside order, so if you use three colors there will be one in the center, one in between, and one at the outside edge.

```coffee
@radialGradient "#F00", "rgb(200,100,0)", @pumpLine.pressure
```

You can use any valid CSS2 colors. CSS3 colors won't work, sadly — that includes rgba and hsl.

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

**Gotchas:** If you put a gradient on an element, and the element disappears, it might be because the element had 0 width or 0 height (eg: a perfectly vertical or horizontal line). If this happens, you'll need to get Ivan's help. There's totally a workaround for this, but it's a bit complicated.

**Advanced:** The radial gradient isn't actually a oval — it's a conic (remember high school math?) — and there are additional properties you can set to manipulate the angle of the cone as it intersects with the plane of your element, creating parabolic gradients of varying steepness. This is super advanced, and if you want to do this you should talk to Ivan, but it's totally possible just by specifying the right properties when calling the radialGradient function.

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
Set/get the stroke color. Be sure to take heed of the [HydraulicLine Warning](#hydraulicline-warning).
```coffee
@stroke = "#FFF"
```

<br>

### @strokeLinecap
The shape of the tip of your paths. Supported values are `"butt"` (default), `"round"`, and `"square"`. Square and butt are similar, but square sticks out a little further past the end of the stroke.

```coffee
@strokeLinecap = "round"
```

<br>

### @strokeLinejoin
The shape of corners in your paths. Supported values are `"miter"` (default), `"round"`, and `"bevel"`. Miter is a sharp point, whereas bevel is a mitre but with the tip cut off. You can customize how much of the tip is cut off using the [not yet implemented] "miter-limit" property — nag Ivan if you want to do this, will only take 5 mins to set up.

```coffee
@strokeLinejoin = "round"
```

<br>

### @strokeWidth
Set/get the stroke thickness. This is experimental and might cause issues with Highlight.
```coffee
@strokeWidth = 3
```

<br>

### @text
If this scope's element contains a `<text>` or `<tspan>` element, the `@text` property will let you set the text content.

```coffee
@text = "I am Excellent!"
```

Be sure there's *some* text inside the text field before exporting the SVG, or it might not export properly.

See also: [align](#align)

<br>

#### @warmup
This function can be used to pre-simulate a certain amount of time, before your simulation starts running normally. The motivating use case is a simulation that includes a dynamic graph, to have the graph filled with history as soon as the user sees it.

To use warmup, add following at the bottom of your [@setup](#setup) function:

```coffee
@warmup 1
```

The number you pass in is how many seconds worth of time to pre-simulate. Test and adjust this value until it's enough to do whatever you need it to (eg: fill in your graph), but not too much more. There's a big performance cost to running a warmup, so you want to do it as little as is practical.

Now, many words of warning. As always, if you need help with this stuff, just ask!

The warmup function is very sensitive to performance. If your ms function is slow, warmup might not be able to pre-simulate all the time you're asking for. In that case, it'll log a warning to the console and abort. Note that performance will vary depending on the power of the user's computer/device. For that reason, warmup will *always* log how long it takes to run, and it will start to warn you if it looks like it's getting close to the limit. If you're having trouble with performance, you can split out the relevant part of your ms function into a custom function, warm that up, and also call that function from your normal ms function.

The warmup function also depends on your ms function being somewhat robust. If you're doing anything fancy (like populating arrays, or doing a ton of work with `dt` and `time`, or causing side effects) you might see glitches. Note that there'll always be a small temporal discontinuity between the end of the warmup and the beginning of the actual simulation. You'll probably never notice, but it's worth bearing in mind.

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


<br><br>

# Controls
`Control` is the tool you use to add GUI controls to your animation. Each control you create is added in order to the Control Panel. The Control Panel layout is dynamic, and adapts based on the size and shape of the viewport.

#### Adjustable Labels
All the controls have optional label text. If you don't want a label, just omit the `name` property. You can customize the text styling slightly:

```coffee
Control.button
  name: "EMERGENCY OVERRIDE"
  fontSize: 20 # default is 16
  fontWeight: "bold" # default is "normal"
  fontStyle: "italic" # default is "normal"
  fontColor: "black" # default is "hsl(227, 16%, 24%)" (dark) or "hsl(220, 10%, 92%)" (light)
```

The font size can be any number. The controls will make a best-effort to adjust their sizing based on the `fontSize` you set.

The font weight can be any multiple of 100 from 100 to 900, the string `"bold"`, or the string `"normal"` (which is the same as not specifying a `fontWeight`).

The `fontColor` can be any valid CSS2 color (no alpha) like `"red"` or `"#f80"` or `"rgb(255,127,0)"`. Please be highly conservative when using text color, as that's a major accessibility factor. If you want to adjust the colors of other parts of controls, please tell me _specifically_ which colors on which controls.

#### Groups
You can add a `group` property to your control definition, specifying a color. All elements with the same group color will be wrapped in a box of that color. Groups are never split across columns, so don't make them too big or you'll be punishing users with small screens.

```coffee
Control.slider
  name: "Main DCV"
  group: "hsl(220, 45%, 55%)"
  snaps: [0.5]
  change: (v)=> # ...

Control.label
  name: "-  0  +"
  group: "hsl(220, 45%, 55%)"

Control.selector
  group: "hsl(220, 45%, 55%)"
```

#### Enable / Disable Controls
You can disable and enable controls as needed. When a control is disabled, it will be faded out and cannot be interacted with by the user. It will still [highlight](#highlight) if the user hovers over some other element in its highlight set, or trigger the other elements in its set to highlight when it is hovered over.

```coffee
pauseSwitch = Control.switch
  name: "Pause"
  active: true
  enabled: false # disable the control by default
  click: (active)-> # ...

pauseSwitch.enabled = true # re-enable the control
```

When enabling/disabling a Selector control, you need to enable and disable the Selector's buttons, not the Selector itself. However, you can ALSO disable the selector (make the entire control, and not just its buttons, fade.) This needs to be done in addition to disabling the selector's buttons. Add an "@" sign, both to the control's name, and to all of the button instances where they refer to that control name, since you have moved the whole thing to the @scope. `@mySelector.enabled` can then be set true/false.

Enabling and disabling popovers must be done to the entire control. We have not found a way to enable/disable individual popover buttons. Same as selectors; add an "@" sign to the control's name, and to all of the places where you reference it, including within the buttons.
`@myPopover.enabled` can then be set true/false.

If you want an example, see the automotive-relay-circuit animation.


#### Controls are Scopes

Controls are Scopes, so they have all the normal scope properties. If you want to change the text inside a control, you can say `myControl.text = "Foo"`. If you want to change the alpha of a control, you can say `myControl.alpha = 0.5`. Note that this functionality is not well-tested, so things will break if you do something weird.

#### A Note About Bound Functions
In the Control examples, you'll see `()=>`, which is a special form of function in CoffeeScript known as a "bound function". You need to use bound functions with controls, or else `@` properties will not work correctly inside the function.

<br>

### Button
```coffee
Control.button
  name: "Start Dinner"
  click: ()=> # ...
```
A button that runs a function when clicked/tapped.

<br>

### Label
```coffee
Control.label
  name: "The Label"
```
A simple text field that you can use to add annotations. It's *highly* recommended that you use the `group` property to associate your label with one or more specific controls. Otherwise, the label might end up wrapped to a different column than the thing it's supposed to annotate. Here's an example of using a label grouped with a slider:

```coffee
Control.slider
  name: "Main DCV"
  group: "hsl(220, 45%, 55%)"
  change: (v)=> # ...

Control.label
  name: "-  0  +"
  group: "hsl(220, 45%, 55%)"
```

<br>

### Popover
A control that allows you to choose a current state from a list of choices. Similar in purpose to [Selector](#selector), but allowing for more choices.

First, you create the popover control.

```coffee
powerLevel = Control.popover
  name: "Power Level"
```

The name is an optional label that will be placed above the control.

Next, you add any number of modes that the popover can be in. In this example, we add three modes.

```coffee
lowPower = powerLevel.button
  name: "Low Power"
  active: true
  click: ()=> # ...

highPower = powerLevel.button
  name: "High Power"
  click: ()=> # ...

excessPower = powerLevel.button
  name: "> 9000"
  click: ()=> #...
```

Notice that the "Low Power" button is marked as active by default. You **must** mark one of your buttons as active.

We've created variables for the three buttons in the popover list, so that they can be accessed later on (eg: if you want to add them to Highlight). You don't have to do this if you don't need it.

One additional feature — you can programmatically open and close the popover panel:

```coffee
powerLevel.open()
powerLevel.close()
powerLevel.toggle()
```

This is useful, for instance, if you'd like to disable the control after selecting one of the buttons.

<br>

### Push Button
```coffee
Control.pushButton
  name: "The Label"
  on: ()=> ...
  off: ()=> ...
```
A button that runs a function when pressed down, and then another function when released.


#### Set the Push Button with Code

You can adjust the setting of the push button on-the-fly using the `setValue` function.

```coffee
# In your setup function:
@pb = Control.pushButton
  name: "The Label"
  on: ()=> ...
  off: ()=> ...

# In your ms function:
@pb.setValue(true) # Turn the push button on
@pb.setValue(false) # Turn the push button off
```

By default, when you use the `setValue` function to control a push button, it will also run your push button button's `on` of `off` function. You can avoid that by passing `false` as the second argument like so:

```coffee
@pb.setValue(true, false) # Turn the push button on without running `on` function
@pb.setValue(false, false) # Turn the push button off without running `off` function
```

There's nothing magic here to stop the user from trying to click a push button button at the same time as your code. If that happens, your code will probably win — BUT unexpected consequences may occur. If you need to lock the user out while animating, or detect if the user has started using the push button (so you can stop animating it in your code), let me know.

<br>

### Selector
A segmented button-like control that can be placed in one of several modes. Kinda like a radio input.

First, you create the selector control.

```coffee
controlSelector = Control.selector
  name: "Control"
```

The name is an optional label that will be placed above the button. Just omit that property if you don't want it:

```coffee
blankSelector = Control.selector()
```

Next, you add any number of modes that the selector can be in.

In this example, we add three modes.

```coffee
extendButton = controlSelector.button
  name: "Extend"
  fontSize: 14
  click: ()=> @control = -1

holdButton = controlSelector.button
  name: "Hold"
  fontSize: 14
  active: true
  click: ()=> @control = 0

retractButton = controlSelector.button
  name: "Retract"
  fontSize: 14
  click: ()=> @control = 1
```

We've created a variable to hold each of the three mode buttons so that they can be accessed later on (eg: if you want to add them to Highlight). This is not required. Also notice that the "None" mode is marked as active by default. It's a good idea to mark one of your modes as active.

If you just need a simple on/off control, you should use a [switch](#switch).

#### Sample Selector Switch Setup

```coffee
setup: ()->
  
  selector = Control.selector()
  
  sinking = selector.button
    name: "Sinking"
    active: true
    click: ()=>
      # @arrowsBlackLine.flow = -1
  
  sourcing = selector.button
    name: "Sourcing"
    click: ()=>
      # @arrowsBlackLine.flow = 1
```

#### Set the Selector Mode with Code

You can adjust the setting of the selector on-the-fly using the `setValue` function.

```coffee
# In your setup function:
selector = Control.selector()

@sinking = selector.button
  name: "Sinking"
  active: true
  click: ()=> # ...

@sourcing = selector.button
  name: "Sourcing"
  click: ()=> # ...

# In your ms function:
@sinking.setValue(true) # Activate this mode (deactivating whichever mode was previously active)
@sinking.setValue(false) # Deactivate this mode (if it's the currently active mode)
```

By default, when you use the `setValue` function to activate a selector mode, it will also run your selector button's `click` function. You can turn that off by passing `false` as the second argument like so:

```coffee
@sinking.setValue(true, false) # Activate this mode, don't run click function
```

There's nothing magic here to stop the user from trying to click a selector button at the same time as your code. If that happens, your code will probably win — BUT unexpected consequences may occur. If you need to lock the user out while animating, or detect if the user has started adjusting the selector (so you can stop animating it in your code), let me know.

#### How to Put a Selector In a Group

To put a selector in a group, you apply the group color to the `Control.selector`, not the buttons:
```
selector = Control.selector
  group: "hsl(220, 45%, 55%)"
```

Remember to remove any `()` after the `Control.selector` call, because that's only needed when there are no arguments. See the tips on [optional syntax](#some-syntax-is-optional) for more.

<br>

### Slider
A slider that runs a function when moved. The function is given the current position of the slider, in the range 0 to 1.

```coffee
Control.slider
  name: "The Label"
  change: (v)=> # ...
```

If you'd like to start the slider at a specific position, use the `value` property.
```coffee
Control.slider
  name: "The Label"
  value: 0.5
  change: (v)=> # ...
```

You can add snap points to the slider, which make it easier for the user to hit a precise value. The `snaps` property is an array of numbers ranging between 0 (the left side) and 1 (the right side). To have a snap at the center, use 0.5.
```coffee
Control.slider
  name: "The Label"
  snaps: [0.5, 0.7]
  change: (v)=> # ...
```

You can label the left or right ends of the slider, to give the user a hint as to what moving the slider will do.
```coffee
Control.slider
  name: "Mood"
  leftLabel: "Bad"
  rightLabel: "Big"
  change: (v)=> # ...
```

The slider can also run a function when first clicked/touched, and then again when released. These functions all receive the position of the slider, in the range 0 to 1.
```coffee
Control.slider
  name: "The Label"
  down: (v)=> # called when the slider is first clicked
  change: (v)=> # called when the slider is moved
  up: (v)=> # called when the slider is released
```

#### Set the Slider Position with Code

You can adjust the position of the slider on-the-fly using the `setValue` function.

```coffee
# In your setup function:
@mySlider = Control.slider
  name: "The Label"
  change: (v)=> # called when the slider is moved

# In your ms function:
@mySlider.setValue(Math.sin(time)/2 + .5)
```

The `setValue` function takes a number between 0 and 1, and moves the slider thumb to that position.

By default, when you use the `setValue` function it will also run your slider's `change` function. You can turn that off by passing `false` as the second argument like so:

```coffee
@mySlider.setValue(newPosition, false)
```

There's nothing magic here to stop the user from trying to move the slider at the same time as your code. If that happens, your code will probably win — BUT, the position the user drags it to will still run your `change` function. If you need to lock the user out while animating, or detect if the user has started adjusting the slider (so you can stop animating it in your code), let me know.

<br>

### Switch
The Switch control is a simple on-off toggle switch.

```coffee
Control.switch
  name: "Pause"
  click: (active)=> # ...
```

The `click` function is given a boolean, which tells you whether the switch is currently turned on or off.

To have the switch on by default, set the `active` property:

```coffee
Control.switch
  name: "Power"
  active: true
  click: (active)=> # ...
```

#### Set the Switch with Code

You can adjust the setting of the switch on-the-fly using the `setValue` function.

```coffee
# In your setup function:
@mySwitch = Control.switch
  name: "Power"
  active: true
  change: (active)=> # ...

# Later:
@mySwitch.setValue() # Toggle the switch
@mySwitch.setValue(true) # Turn the switch on
@mySwitch.setValue(false) # Turn the switch off
```

By default, when you use the `setValue` function it will also run your switch's `click` function. You can turn that off by passing `false` as the second argument like so:

```coffee
@mySlider.setValue(null, false) # Toggle the switch, don't run the click function
@mySlider.setValue(true, false) # Turn the switch on, don't run the click function
@mySlider.setValue(false, false) # Turn the switch off, don't run the click function
```

There's nothing magic here to stop the user from trying to flip the switch at the same time as your code. If that happens, your code will probably win — BUT unexpected consequences may occur. If you need to lock the user out while animating, or detect if the user has started adjusting the switch (so you can stop animating it in your code), let me know.

#### Get the Switch's Setting with Code

You can get the setting of the switch on-the-fly using the `isActive` function.

```coffee
# In your setup function:
@mySwitch = Control.switch
  name: "Power"
  active: true
  change: (active)=> # ...

# Later:
@mySwitch.isActive() # Will be true or false
```


### Unsanctioned usages that may break one day

#### Change the colour of the switch
This is very handy for faults. You must add "SVG" to the takes, and make sure your switch is assigned to a variable on scope.

```coffee
@open1Ctrl = Control.switch
  name: "Open 1"
  click: (active)=>
    SVG.attrs @open1Ctrl.element.firstChild, fill: "#f00" if active
```

See [Epiroc HVIL Battery internal](https://www.lunchboxsessions.com/materials/battery-electric/hvil-battery-internal-simulation) for a working example.

#### Change the name of the switch when its state changes
```coffee
@released = Control.switch
  name: "Released"
  click: (active)=>
    @released.text = if active then "Released" else "Applied"
```

See [Epiroc MT54-65 Brakes](https://www.lunchboxsessions.com/materials/minetruck-mt54-and-mt65/brakes-electrical-simulation) for a working example. 



<br><br>


# Tools

Here are various tools you can use in your SVGA code. Each of them need to be added with `Take` before they can be used.

<br>

## Convert
You can use this tool to convert units.

Here's a table showing all the supported conversions at the time of writing.

|  A   |  B  | Notes      |
|------|-----|------------|
| psi  | kPa |            |
| psi  | bar |            |
| gal  | L   | US Gallons |
| cc   | in3 | _Inches cubed_ isn't really a thing 🤷 |
| in   | mm  |            |
| in   | cm  |            |
| in   | m   |            |
| in2  | mm2 |            |
| in2  | cm2 |            |
| lb   | kg  |            |

You can convert in either direction — A to B, or B to A. Here's an example converting `in` to `cm` and vice versa.



```coffee
Take "Convert", (Convert)->
  # Inches to centimeters
  console.log Convert.in.cm(1) # logs 2.54

  # Centimeters to inches
  console.log Convert.cm.in(2.54) # logs 1
```

* Note that you must use the correct capitalization for units — thats `kPa` and `L` — to help reinforce our [writing standards](https://github.com/cdig/docs/wiki/Writing-Standards#units-of-measurement). 
* Also note that this `Convert` tool is incomplete and underdesigned. We'll eventually want something more comprehensive. (eg: why `cc` and not `cm3`?)

Here's some copy-paste-ready code to add the units selector.
```coffee
units:0 #if 0, US. If 1, metric. If 2, bar
unitsGroup: "hsl(220, 17%, 68%)"
```

```coffee
      unitsSelector = Control.selector
        name: "Units"
        group: @unitsGroup
        fontColor: "dark"
        
      usUnits = unitsSelector.button
        name: "US"
        active: true
        fontSize: 15
        click: ()=>
          @units = 0
          
      metric = unitsSelector.button
        name: "Metric"
        fontSize: 15
        click: ()=>
          @units = 1
          
      bar = unitsSelector.button
        name: "Bar"
        fontSize: 15
        click: ()=>
          @units = 2
```

<br>

## Ease
A bunch of little easing functions.

They take an input number and a lower/upper input range that that number should sit between, and remap the number to the same relative position between a lower/upper output range.

The most common ease function is `Ease.linear`:

```coffee
Take "Ease", (Ease)->
  # Ease.linear(input, inputMin, inputMax, outputMin, outputMax)
  Ease.linear(5, 0, 10, 0, 100) # The result will be 50
```

There are other ease functions, which bias the value based on a curve. Here are their signatures, so you can see the default values:

```coffee
# Note, this one takes a special argument in the #2 position
Ease.power(input, power = 1, inputMin = 0, inputMax = 1, outputMin = 0, outputMax = 1, clip = true)

# This is the same as calling Ease.power() with a power of 2
Ease.quadratic(input, inputMin = 0, inputMax = 1, outputMin = 0, outputMax = 1, clip = true)

# This is the same as calling Ease.power() with a power of 3
Ease.cubic(input, inputMin = 0, inputMax = 1, outputMin = 0, outputMax = 1, clip = true)

# This is the same as calling Ease.power() with a power of 4
Ease.quartic(input, inputMin = 0, inputMax = 1, outputMin = 0, outputMax = 1, clip = true)

# This one hasn't been tested yet. Try it out and let me know!
Ease.sin(input, inputMin = 0, inputMax = 1, outputMin = 0, outputMax = 1, clip = true)
```

Knowing the default values is handy if you're doing normalized math:

```coffee
# Great way to map something into a normalized range
Ease.linear myValue, -1, 1

# Great way to apply curvature but stay normalized
Ease.power myValue, myExponent
```

### Ramp

There's one special easing function unique to SVGA, for easing from one value to another at a certain rate. This is super handy for time-based animation (rather than frame-based animation).

```coffee
Take "Ease", (Ease)->
  # Here's the signature:
  # newCurrentValue = Ease.ramp(currentValue, targetValue, rateOfChange, dt)

  # Here's how you use it:
  currentSpeed = Ease.ramp(@currentSpeed, targetSpeed, @deltaSpeed, dt)
```

### Clip
If you have a value and you want to ensure it's between a lower bound and an upper bound, `Ease.clip` is here to help:

```coffee
Take "Ease", (Ease)->

  value = Math.random() * 10
  minValue = 3
  maxValue = 7

  # Result will be a random value from 0 to 10, cropped to the range 3 to 7
  Ease.clip(value, minValue, maxValue)  
```

You know it's time to use Ease.clip if you ever see yourself writing the following:

```coffee
# Don't do this!
if value > 10
  value = 10
else if value < -10
  value = -10

# Do this!
value = Ease.clip(value, -10, 10)
```

<br>

## Flow Arrows
Here's an example of creating and using flow arrows.

```coffee
@arrows = FlowArrows @line, {x:0,y:0},{x:0,y:100},{x:50,y:0},{x:50,y:100}

Control.slider name: "Pressure", change: (v)=> @arrows.pressure = v * 100
Control.slider name: "Flow",     change: (v)=> @arrows.flow = v
Control.slider name: "Volume",   change: (v)=> @arrows.volume = v
```

In the example above, `@arrows` is an **arrows instance**. `@line`, which is assumed to be a [HydraulicLine](#hydraulicline) instance, will be referred to as the **arrows container**, and it will be used as the parent scope of the arrows instance.

#### markerBox
If there is a markerBox anywhere inside the arrows container, this indicates that you are using invisible lines, and the system will hide all children of the arrows container. One gotcha: make sure you use the right arrows container when you call `FlowArrows`, otherwise you might find that portions of your schematic suddenly disappear — if you're using a markerBox, then the arrows container should contain only invisible lines and the markerBox.

### Instance Hierarchy
An arrows instance contains several layers. In order from outer to inner:

1. the **arrows instance** (also known as a "Set" in advanced usage), encompassing...
2. one or more **segments**, encompassing...
3. individual **arrow** objects.

Both the arrows instance and the segments support all the [instance properties](#instance-properties) listed below. That is, you can adjust the flow for an entire arrows instance (and everything it contains), or just for one segment within it. To figure out the name of a segment, mouse over an arrow and look in the browser console.

### Initial Setup Troubleshooting
* Do the arrows have a pressure?
* Is the line segment shorter than 200? Change the `MIN_SEGMENT_LENGTH` property at the top of `setupArrows()`
* Is there a group inside of the arrows symbol? If so, be careful. Groups seem to be evil if a single group is all that is inside the symbol. Break it apart. If everything inside the symbol is in a group(s), then the arrows might show up in the wrong spot on the simulation.

### Instance Properties

#### flow
```coffee
@arrows.flow = 1
```
Adjusts the speed of arrows movement. The typical range is -1 to 1, but you can use any number. Please only use this property to convey the speed of fluid flow. Do not use this just for visual effect/emphasis — it must *mean* "rate of flow".

#### pressure
```coffee
@arrows.pressure = Pressure.drain
```
Adjusts the pressure color of the arrows. Compatible with other pressure features used throughout SVGA, including values from the [[Pressure]] tool and scope [[@pressure]] values.

#### scale
There's an `@arrows.scale` property, but it's deprecated in favour of `@arrows.volume`.

#### visible
```coffee
@arrows.visible = false
```
Sets whether this arrows instance (or segment) is visible. Only boolean values are allowed (which is why this property isn't named "alpha"). If an arrows instance is invisible, all the segments within it are invisible regardless of their visibility value.

#### volume
```coffee
@arrows.volume = 1
```
Adjusts the size of the arrows, representing the volume of flow.

### System Properties
The FlowArrows system offers a number of configuration options. These options apply to any `FlowArrows` calls that come afterward, so you can use different values for different sets of arrows.

That said, it's *highly* recommend that you stick to the default values. Some of these options are pretty ill-considered, and when FlowArrows was first ported from Flash it... wasn't done with a great deal of care. So the way that they work now might change (or *disappear*) in a future version. Better to ween yourself off these customizations while you can.

#### CONNECTED_DISTANCE
```coffee
FlowArrows.CONNECTED_DISTANCE = 1
```
How close must two physically-disconnected points be to be treated as part of the same line?

#### FADE_LENGTH
```coffee
FlowArrows.FADE_LENGTH = 50
```
Over how great a distance do Arrows fade in/out?

#### MIN_EDGE_LENGTH
```coffee
FlowArrows.MIN_EDGE_LENGTH = 8
```
How long must an edge be to survive being culled?

#### MIN_SEGMENT_LENGTH
```coffee
FlowArrows.MIN_SEGMENT_LENGTH = 200
```
How long must a segment be before we put arrows on it?

#### SCALE
```coffee
FlowArrows.SCALE = 0.5 # Note: The default is now 0.5, not 1
```
Visible size of arrows is multiplied by this value. It's not factored in to any of the other size/distance/speed values.

#### SPACING
```coffee
FlowArrows.SPACING = 600
```
APPROXIMATELY how far apart should arrows be spaced? (+/-)50%

#### SPEED
```coffee
FlowArrows.SPEED = 200
```
The speed Arrows move per second when flow is 1.

<br>

## Highlight

```coffee
Take "Highlight", (Highlight)->
```

The Highlight tool makes a set of elements light up when you tap or hover any one of them.

```coffee
Highlight @thing1, @thing2
```

You can use it to light up a Control instance, too.

```coffee
button = Control.button name: "Button" ...
Highlight button, @thing1, @thing2
```

### How It Works
If a given element (or any descendant) has a stroke or fill, then when the highlight becomes active that stroke or fill will be replaced with an animated gradient. The original stroke or fill is restored after 4 seconds. To preserve detail, one of three gradients will be used — light, dark, or medium — depending on whether the stroke/fill is pure white, pure black, or otherwise. The highlight effect will be activated if the element is hovered over with a mouse, or tapped with a finger. For performance reasons, we won't activate the hover effect if the user slides their finger over a highlight symbol — it must be a direct tap. Only one group of elements will be highlighted at a time. The quality of the effect will vary depending on frame rate.

#### Highlighting Controls
When you add a [Control](#controls) to a highlight set, it behaves a little differently than other elements. When the control is hovered over, it will not highlight, but the other things in its set will. When you hover over a different element in the set, the control will highlight.

### Rules
Please keep in mind the [restrictions on touch input](Input#restrictions-on-touch-input).

Exception: So long as each highlight group has at least one element that is obviously touchable and large enough to touch, then the entire group gets a pass. It's only when the entire group is untouchably small, or does not have an obviously touchable element, that the group is violating the restrictions.

### Known Issues
* If you try to set a Highlight on an element that is hidden with `@alpha = 0` during setup or during the first ms, the Highlight effect may not work. Workaround: For example, if you're building a pilot operator on a valve, and you want to show and hide a red box for the "active" state, you should put the red box on a separate layer under the black outline, and only hide that red box — that way, the black outline will still receive the highlight effect. If you run into a situation where this workaround doesn't cut it, talk to Ivan to get set up with some tools you can use to have more control over when things are executed.
* If you try to set a highlight on an anonymous child (eg: `child1`, `child2`) of a HydraulicLine (or possibly HydraulicField, or other symbols that have some sort of automatic coloring behaviour), the child might not restore the correct color after the highlight ends. Workaround: You can make your anonymous child a proper symbol instance (eg: give it a name with "line" so that it becomes a HydraulicLine).
* To highlight a field or line, place a copy of it (it may need to be a non-hydraulic pressure object) on top of the original field or line and make it invisible by code. You can highlight an invisible symbol as long as you change the alpha using rgba. For example, in the setup code: `@pilotOil.stroke = "rgba(0, 0, 0, 0)"` or `@pilotOil.fill = "rgba(0, 0, 0, 0)"` (note: you need to specify either stroke or fill - if you don't, you'll get an error about trying to call highlight every frame.)
* Highlight does not work correctly on [HydraulicField](#hydraulicfield) instances that are used with @voltage. This is an unsupported use case.

<br>

## HUD

```coffee
Take "HUD", (HUD)->
```

The HUD is a little display in the top left corner that makes it easy to see live-updating information about your animation.

In the example below, `powerLevel` is a number that just keeps climbing up and up. We can keep an eye on it (to see if it gets over 9000, perhaps) using the HUD:

```coffee
ms: (time, dt)->
  powerLevel++
  HUD "Power Level": powerLevel
```

We called `HUD`, and we fed it a name (`"Power Level"`) and a value to show next to that name (whatever is currently stored in the `powerLevel` variable).

You can show multiple values like this:

```coffee
ms: (time, dt)->
  HUD "Shields": shieldPower
  HUD "Phasors": phasorPower
  HUD "Speed": warpPower
```

In addition to your custom values, two values are always displayed: Nodes and FPS.

#### Nodes
The Nodes count gives you a _rough_ indication of how complex your SVG graphic is, by counting the number of distinct elements are present in the element hierarchy. The more nodes you have, the more likely it is you'll have a performance problem. Of course, it's possible to have a low node count and still run into performance problems (eg. from gradients, transparencies).

#### FPS
This shows you how quickly or slowly your animation is running.

If you want to temporarily hide the HUD, you can run your animation with `?dev=false` appended to the URL — for example: `localhost:3000?dev=false`.


<br>

## Pressure

```coffee
Take "Pressure", (Pressure)->
```

The `Pressure` tool provides nice human-readable names for the most important pressure numbers.

```coffee
Pressure.black = 101
Pressure.white = -101
Pressure.vacuum = -2
Pressure.atmospheric = -1
Pressure.drain = 0
Pressure.zero = 0
Pressure.min = 1
Pressure.med = 50
Pressure.max = 100

Pressure.electric = 1000
Pressure.magnetic = 1001
```

You can assign these values directly to your scopes, arrows, etc.
```coffee
@pressure = Pressure.drain
@child2.pressure = Pressure.min
@arrows.segment3.pressure = Pressure.vacuum
```

You can also use custom colors - **Please use arbitrary pressure colors sparingly!**
```coffee
@arrows.pressure = "hsl(210, 100%, 50%)"
```


<br><br>

# Dynamic Drawing
It is totally possible to do dynamic drawing in SVGA. There are a handful of low-level tools available via Take, capable of creating and animating everything from simple lines and shapes to complex morphing paths and procedural geometry. These tools aren't going to be documented, since they're technically "private APIs" — code that is part of the inner workings of SVGA. If you need to do dynamic drawing, talk to Ivan.


<br><br>

# Deployment Requirements
Here are the technical requirements your SVGA needs to follow in order to be fit for deployment.

Please don't wait until you've finished building your animation to check this stuff.

Remember, these requirements are determined based on the needs of our most disadvantaged users — people with low-end devices, people in countries with unreliable internet, people with poor eyesight or who have trouble with fine motor skills, people with limited access to computers or who are unfamiliar with technology.

#### File Size
> No deployed SVGA may be larger than 800kb.

#### Performance
> No deployed SVGA may drop below 10 FPS on the Office iPad Air 2.

#### Touch Affordance
> All touchable things must be obviously touchable. [More info](#restrictions-on-touch-input).

#### Touch Size
> No touchable thing may have a tap area smaller than 48 pixels on any axis. [More info](#restrictions-on-touch-input).

<br>

### Recommendations
In addition to the above hard requirements, here are a few things to check or do just before you put a fork in your SVGA.

1. Spend a bit of time playing with your SVGA on the iPad, on your iPhone, and on the Windows touchscreen — the way they each work is quite a bit different. Your SVGA should be as easy to figure out when using touch as it is when using a mouse.
1. Please remove your `console.log` statements. They have a slight performance cost, and they make it harder for Ivan to work on other systems in and around your content.


<br><br>

# Restrictions on Touch Input

#### Size
**Elements must be 48 pixels wide and tall, or greater, in order to be reliably tappable.**

You can easily gauge this size visually by looking at a button in the Control Panel, which will be 48 pixels tall. In addition to making an element greater than 48 units wide and tall, you should also leave a bit of extra space around the element so that the user is less likely to accidentally interact with the wrong element.

Highlight elements are granted a [slight exception](Highlight#exceptions) to this rule.

#### Affordance
**The correct way to teach the user that a GUI element is interactive is by making it look like it will respond when touched.**

There are a thousand ways to do this, and if you spend any amount of time playing around in the iOS user interface you'll see a ton of great examples. What you will not see is a giant arrow labeled "Tap Here", pointing to the interactive element. That paradigm is bad; let's not do that. If you have a choice between...
* making something look like a real world object, but in a way that doesn't make it obviously touchable, and
* making something look like a standard GUI element like a button or slider...

...you must choose the latter. It's not good enough to pick the former, and then add some textual annotation that tells the user what to do.

Highlight elements are granted a [slight exception](Highlight#exceptions) to this rule.


<br><br>

# Performance Tips

Here are some things that are known to be slow, many of which will also bloat up your SVG file and push you over that 800kb limit.

* Excessive geometric detail
  * Keep your GA graphics clear and simple. Don't draw lots of little fiddly bits. Just convey the overall shape.
  * If you've made a lot of edits to a shape, it probably has a lot of useless vertices, which will slow down your animation. Clean up your drawings by removing those verts, or by finding ways to avoid them in the first place, or by doing a clean redraw of a shape you poked-and-prodded into existence.
* Transparencies
  * Avoid these entirely. Find ways to depict the same imagery but using only opaque shapes.
* Gradients
  * ...though we don't know if it's the number of gradients, or the number of pixels covered by gradient.
  * Our new art style uses gradients sparingly, so this is largely a solved problem.
* The Way Flash Exports Stuff
  * Flash does a terrible job with dashed lines. Please draw solid lines and use the [@dash](#dash) feature to make them look dashed.
  * Flash splits shapes into a stroke shape and a fill shape, so you end up with twice as much geometry data.
  * Flash includes a lot of random garbage data — I strip out as much as I can, but there's some unused stuff that I can't remove since I can't tell that it's safe to remove it.
  * Flash wraps text elements with clip paths, which add nothing and sometimes cause text to be cut off. Ugh!
  * All of this is done so that the SVG more closely matches the graphic you drew in Flash (since you can draw stuff in Flash that can't be naturally represented in an SVG).
  * I put a lot of work into making SVGA fix these issues automatically, but I can only do so much. Future tools will be better (and we won't have to deal with Flash weirdness).


<br><br>

# CoffeeScript Tips

CoffeeScript is a powerful programming language, but it has some rough edges. These tips should help you make the best of it.


### The Existential Operator

If you want to know whether a variable has a value or not, you want the _existential operator_: `?`

```coffee
myVariable = null
console.log myVariable? # will log "false", meaning myVariable has no value

myVariable = 5
console.log myVariable? # will log "true", meaning myVariable has a value
```

Here's how you'd use it to only set a variable if it doesn't already have a value.

```coffee
if not myVariable?
  myVariable = 5

# Or as a 1-liner
myVariable = 5 unless myVariable?

# Or as a conditional assignment
myVariable ?= 5
```

### Some Syntax Is Optional

```coffee
# Function call with no arguments — parens are required
someFunction()

# Function call with arguments — parens are optional
someFunction(true)
someFunction true

# Object — braces are optional
myObject = { baby: true }
myObject = baby: true

# Now let's put it all together!

# Function call with an object as an argument, split over two lines,
# shown with braces and parens:
someFunction({
  baby: true
})

# Same as above, but with optional braces and parens omitted
someFunction
  baby: true
```

### Getting a Child by Name, Dynamically

Normally, you access a child by name _statically_, like so:

```coffee
@field1.alpha = 0
```

You can also access a child by name _dynamically_, like so:

```coffee
@["field1"].alpha = 0
```

What's special about this is that you can build that string on the fly:

```coffee
name = "field" + "1"
@[name].alpha = 0
```

Or even:

```coffee
name = "field"
index = 1
@[name + index].alpha = 0
```

The special sauce here is the `@[]` syntax. You put a string with the name of a scope property inside the square brackets, and it gives you that scope property to work with as needed.

Here's why this is useful.

If you have a bunch of child symbols that all have the same name with a number appended, and you want to do something with all of them at once, you can use the following pattern to bulk-update them.

In this example, we have children named field1, field2, field3... up to field8, and we want to set them all to atmospheric pressure.


Normally you'd write...

```coffee
field1.pressure = field2.pressure = field3.pressure = field4.pressure = field5.pressure = field6.pressure = field7.pressure = field8.pressure = Pressure.zero
```

But instead, you can write this:

```coffee
for i in [1..8]
  @["field" + i].pressure = Pressure.zero
```

Here's one more example. Let's say you have 3 fields, 3 lines, and 3 arrows, named like field1, field2, field3, line1, line2, etc.. and you want to update them all to zero pressure.

```coffee
for name in ["field", "line", "arrow"]
  for i in [1..3]
    @[name + i].pressure = Pressure.zero
```

<br><br>

# Known Issues

#### The word "FILL" is replaced with "F"
One of the preprocessing steps in cd-core replaces text strings with various shortened versions, including "FILL" with "F", "STROKE" with "S", and so forth. This is done to normalize the output from Animate. If you're trying to put some text in your SVG that includes the letters "FILL" (all caps), you'll need to spell it "fill" (lowercase) and then use `SVG.attrs` to set the element to `style: "text-transform: uppercase"`.

<br>

<br><br>

# Recent Changes

<br>

### 2022-06-18
* Add [@ms](#ms), a new function that runs your code exactly 1000 times per second.
* Add [@rawTick](#rawTick), a function that Ivan will use for special dynamic drawing code.
* Deprecate [@tick](#tick)

<br>

### 2022-04-12
* Add `Voltage.inert`

<br>

### 2022-03-02
* Added the [Convert](#convert) tool for unit conversions.

<br>

### 2021-10-08
* Previously, if you set `@alpha = 0` or `@alpha = false`, the element would be removed from the DOM. This improved performance on old/slow devices, which was helpful 5 years ago but these days doesn't matter much, so this optimization has been removed.

<br>

### 2021-09-21
* Added the [@strokeLinecap](#strokelinecap) and [@strokeLinejoin](#strokelinejoin) scope properties.

<br>

### 2021-08-12
* [@initialWidth](#initialWidth) and [@initialHeight](#initialHeight) are now deprecated. They have a massive performance cost, and are rarely used. Instead of using them, just hard-code the sizes of elements into your symbol code (which is what we all do normally anyway, it's fine). If you really need to use them, set the `enableInitialSize` config property.

<br>

### 2021-04-01
* You can now [warmup](#warmup) your ms functions. Simulator go brrrrrrr.

<br>

### 2021-03-09
* You can now turn scope elements' [pointerEvents](#pointerEvents) on and off.

<br>

### 2021-03-08
* The [Popover](#popover) panel can now be opened, closed, or toggled via code.

<br>

### 2020-10-13
* Changes to [background config](#background)
  * Breaking change: `background: false` now creates a white background instead of a transparent background.
  * Added new value `background: "none"`, which gives the SVGA a transparent background.
  * The above changes were introduced to keep [BackgroundCover](#backgroundcover), [ManifoldBackground](#manifoldbackground), [labels](#labels), and [ColorContainer](#colorcontainer) from breaking when used with the recommended `background: none` when embedding in cd-module.

<br>

### 2020-07-20
* Remove the last traces of animate/schematic mode.

<br>

### 2020-03-24
* Automatically [dash](#dash) pilot lines named `dashed` inside hydraulic lines.

<br>

### 2020-03-09
* Added support for [ColorContainer](#colorContainer).

<br>

### 2020-03-04
* Added support for [ManifoldBackground](#manifoldbackground) symbols.

<br>

### 2019-07-03
* You can now set a `leftLabel` or `rightLabel` on [sliders](#slider).

<br>

### 2019-05-07
* New tip on [Getting a Child by Name, Dynamically](#getting-a-child-by-name-dynamically)
* New function [Ease.clip](#clip) for making sure a number is between a lower and upper bound.

<br>

### 2019-05-07
* New section on [CoffeeScript Tips](#coffeescript-tips)
* Added a tip for using [Control.selector with groups](#how-to-put-a-selector-in-a-group)

<br>

### 2019-02-08
* Add experimental support for controlling the state of [Push Buttons](#set-the-push-button-with-code), [Selectors](#set-the-selector-mode-with-code), and [Switches](#set-the-switch-with-code) via code.
* Fix support for enabling/disabling Selectors.

<br>

### 2018-12-10
* [Set the position](#set-the-slider-position-with-code) of a [slider](#slider) through code.
* [Adjust the text color](#adjustable-labels) of controls.

<br>

### 2018-05-31
* Added the `down` and `up` handlers to the [slider control](#slider).

<br>

### 2018-03-26
* Added the [@strokeWidth](#strokewidth) scope property.
  * This is experimental and might cause issues with Highlight.

<br>

### 2017-11-29
* Now that we have a new office iPad, we have a new performance criterion: 10 FPS minimum.
  * When checking your animation, turn on all the bells and whistles and then nav the animation around like crazy. If the FPS dips below 10 for more than a split second, you **must** simplify your graphic.

<br>

### 2017-11-21
* The content resizing / layout code has been completely rewritten (again).
  * The control panel should do a better job of picking a size and position that works best for the current content and screen.
  * Support for the `controlPanel` [config properties](#configcoffee) (`vertical`, `x`, and `y`) has been removed.
* The [slider control](#slider) should now block page scrolling when you use it on a touch screen, which feels much nicer.
  * The exception is touchscreen Windows, which is super inconsistent between browsers and —sigh— not a priority. The mouse works fine, touch mostly works fine. If you're testing stuff there, and touch is weird, don't sweat it.
* You no longer need the `setTimeout` / `blocking` code on your controls to make them work better on iOS.
* Simple inertial scrolling has been added for touchscreen nav. It's not *the best* implementation, but it feels a bit better than not having it.


<br>

### 2017-11-06
* There's a new "Settings" button in the top left corner, which brings up a settings panel.
  * It includes a slider for background color, and on-off switches for [Flow Arrows](#flow-arrows), [Highlights](#highlight), and [Labels](#labels). These settings are all persisted on the local computer, which should be a nice enough user experience (for now).
  * You can add [metadata](#meta) to your `config.coffee` file, which will show up in the settings panel.
  * There's an automatic copyright at the bottom of the panel.
  * You can hide the settings button using the [settings](#settings) property in your `config.coffee` file.
* You can now [enable/disable controls](#enable-disable-controls).
* The standard [symbol](#symbols) code has been improved. It's worth taking a look at the [default symbol template](https://github.com/cdig/svga-starter/blob/v4-1/dist/source/symbol.coffee) if you haven't seen it yet.
  * You no longer need `return scope =` on the third line of your symbol. Everything below that point can be un-indented 1 step, which is super nice.
  * The list of Takes has been updated to include all the stuff you'll likely ever need: [Control](#controls), [Ease](#ease), [FlowArrows](#flow-arrows), [Highlight](#highlight), [HUD](#hud), [Pressure](#pressure), [Symbol](#symbols).
  * Existing symbols will continue to work, so there's no need to worry.

<br>

### 2017-11-02
* Added a `snaps` property to [sliders](#slider).
* Changed the [Highlight behaviour for controls](#highlighting-controls).

<br>

### 2017-10-17
* The animation resizing, navigation, and panel layout systems were rewritten.
  * The control panel should no longer cover your animation content.
  * SVGAs embedded into cd-module no longer require an `x-autosize` attribute.
  * Stage nav is no longer possible in SVGAs embedded into a cd-module, since that created problems for users on touch devices.
* The FPS display in the top left corner is now known as the [HUD](#hud), and has expanded functionality.
* You can [group](#groups) controls together into a colored box.

<br>

### 2017-10-03
* There's a new [Label](#label) control.
* You can [customize the label text](#adjustable-labels) on all controls.
* The [minimum allowable performance](#performance) on the office iPad is now 2 FPS, rather than 5 FPS. We'll be getting a new iPad soon, at which point we'll change the FPS limit again to better reflect our user experience goals.

<br>

### 2017-09-30
* The [Slider control](#slider) text label used to be inside the draggable "thumb", but was pulled out so that it sits above the control. The thumb is now a small circle, so that longer labels don't interfere with usability.
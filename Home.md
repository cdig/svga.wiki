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
  * [AC Lines](#ac-lines)
  * [Highlight](#highlight)
  * [HUD](#hud)
  * [Pressure](#pressure-2)
  * [Units](#units)
* [3D Models in SVGA](#3D-Models-in-SVGA)
* [Dynamic Drawing](#dynamic-drawing)
* [Live Sensor Data Integration](#live-sensor-data-integration)
* [Circular/Segment Chains](#dynamic-chains)
* [Particle Systems](#particle-systems)
* [Legacy Chains](#legacy-chains)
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

#### legend
* `true` will show the symbol "Legend"
* `false` will hide the symbol "Legend"
Handy for when you have a legend outside of the live schematic in your embedded html, but still want to show the legend if it's not embedded.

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
  click: (active)=> # ...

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

You can add space to the label to shift a label due to a snap point, or add multiple labels spaced out by adding a non-breaking space. The example below would shift the right label to the left by 3 spaces.
```coffee
Control.slider
  name: "Mood"
  leftLabel: "Bad"
  rightLabel: "Big<0xa0><0xa0><0xa0>"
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
This CANNOT be combined with highlight on the same control. Highlight will restore the original green on mouse-out.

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

## AC Lines

AC Lines are baked lines with animated AC dots.

### Create
Add `ACLine` to your `Take`. Then put this in setup just like Flow Arrows
```coffee
@myLine = ACLine @myLine, {x:, y:}, ...
```

### Dot Appearance

```coffee
@myLine.phase = 0      # Red (120 = Green, 240 = Blue)
@myLine.voltage = Voltage.max
@myLine.flow = 0.5     # 0–1 current animation
```

-   `phase` accepts any value from `0–360` for blended colours.
    
-   `voltage` controls dot saturation.
    
-   `flow` controls dot movement/intensity.
    

### Dot Size & Spacing

```coffee
ACLine.SCALE = 1.3
ACLine.SPACING = 60
```

Or set an individual line size:

```coffee
@myLine.scale = 1.3
```

### Line Colour

The line itself uses the `ac` namespace:

```coffee
@line.ac.phase = 0
@line.ac.voltage = Voltage.max
```

**Why the** `ac` **namespace for lines and not dots?**  
For AC lines, both phase and voltage determine the line colour, so they are grouped under .ac. This also preserves backward compatibility with existing line properties.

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

You can save highlights to variables and call "flashOnce" on them. This is useful to inform users what highlight groups they can interact with. Here is an example:
```coffee
@h1 = Highlight @dcVoltText, @LL.dcVolt 
@showHButton = Control.button
        name: "Highlight Hints"
        click: ()=>
          @h1.flashOnce 10, 1000 # this will wait for 10ms, then turn on the highlight for 1s, then turn it off.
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
<br>

### Units

The learners unit system is passed through to an embedded SVGA if loaded in a cd-module or when a SVGA is standalone.

You can append `?units=imperial`,  `?units=si`, `?units=bar` to either your localhost tab while developing an SVGA or to a hosted SVGA on the live site for debugging.


#### Units in Drawings

You can specify instance names in an Animate drawing and only the one matching the user’s choice will show. This can be done to any instance you wish to be different based on unit selection.

The syntax for these names is as follows:

```
pressureLabel_imperial
pressureLabel_si
pressureLabel_bar
```

* Symbol names don’t count this must be the instance name.
* This is case sensitive, the ending must be all lowercase.
* If `Mask` appears in the name this will not work.
* You cannot have two of these show at once, if SI and bar are identical, you should use code instead.

#### Units in Code

You can import `Units` in your `Take` statement at the top of any SVGA

You can use `Units.pick` to have a dynamically changing readout with 3 separate values.

```coffee
@pressureLabel.text = Units.pick "3000 psi", "2000 kPa", "1000 bar"
```

* The values must go in the order `Units.pick imperial, si, bar`.
* If you omit the bar value from `Units.pick` bar users will see the SI value.
* Setting a text value is free and won’t write to the DOM if it’s value doesn’t change.
* This works in the `setup` and `tick` or `ms` functions.

There is also a way to change the value of the unit preference with code, Here is an example of a control that toggles between two unit selections:

```coffee
Control.switch
	name: Unit Preference(SI)
	active: Units.get() is "si"
	click: (isActive)-> Units.set if isActive then "si" else "imperial"
```

* This toggles between SI and Imperial, if the user’s unit selection is already SI this is active by default.

The two commands will work anywhere else in code just like `Units.pick`

`Units.get()` will retrieve the current unit selection, this will return `"imperial"`, `”si”`, or `”bar”` as strings.

`Units.set(unitSelection)` takes in `"imperial"`, `”si”`, or `”bar”` as an argument and will change the current unit selection.

#### Debugging Units

These parameters on the end of your url will force overwrite any unit selection: `?units=imperial`,  `?units=si`, `?units=bar`

You can also use the console in your browser the change unit selection using this command, this is live updating so no need to reload the page in most cases: `Make().Units.set("bar")`

This will check the active unit selection in your console: `Make().Units.get()`

You can force unit selection by setting the `Config` variable units to any of these strings, `imperial`, `si`, `bar`. This is not recommended as it overwrites a learners choice, only use this in a case where the SVGA is supposed to be in SI or Bar values only.

<br><br>

## 3D Models in SVGA

SVGAs supports the integration of `.glb` 3D models. By using the `Model` scope, you can render interactive 3D panels, trigger animations, manipulate mesh properties, and link 3D objects other 2D objects and controls.


### 1. Initial Setup
To add a 3D model, put the .glb file in your source folder. add `["Model"],(Model)` to you're Take, and define the `Model.createPanel` method within your `setup: ()->` block.

```coffeescript
setup: ()->
    Model.createPanel
        model: "compressor_unit.glb" # Located in your source/cdn models folder
        debug: true                  # Displays logs for clicks, morph targets, and animations
        
        panelSettings:
            x: 1750
            y: 575
            width: 800
            height: 1200
            backgroundColor: "#dadada" # Use 'none' for fully transparent, and "#00000055" for translucent black etc.
            fullscreen: false # When true, your model will take up the entire screen ignoring x,y,width,height
            borderRadius: "5px"
        
        initialCameraPosition: 
            x: -274.40, y: 85.20, z: 174.10

        useCustomLighting: false  # If false, basic lighting will be added automatically. If true, you will need to add your own lights with code
        orbitAndZoom: true # Allows user interaction with the camera
        blockNav: true     # Prevents 3D mouse events from panning the background SVG
    
    .then (@panel) => 
        # The panel is now ready. Initialize your 3D logic here.
```

### 2. Camera Management and Lighting
The camera automatically points to the origin `(0,0,0)`. To find the perfect angle for your `initialCameraPosition`, use the debug helper:

```coffeescript
Control.button
    name: "Get Camera Pos"
    click: () =>
        @panel.logCameraPosition() # Check the console for coordinates
```
You can reset the camera position to it's default with `@panel.resetCamera()`. It's nice to put this in a Control button for the users.
> **Note:** To access the THREE.js camera instance, use @panel.camera

You can add lights to your scene with THREE.js
```coffescript
light = new THREE.DirectionalLight "#FFF", 3.1
light.position.set 100,100,100
@panel.scene.add light  
```
> **Note:** To access the THREE.js scene instance, use `@panel.scene`. You can also access the renderer via `@panel.renderer`

You can also add HDR maps
```coffescript
@panel.useHDR 'svga-models/acoustical_shell_1k.hdr', 1.5 #  Here, 1.5 is the brightness
```
---

### 3. Interacting with Meshes
You can grab handles to specific meshes within your `.glb` file to add interactivity or data-linking.

#### Selecting Objects
```coffeescript
# Single object with events
@engine = @panel.getObject 'Engine_Mesh',
    mouseDown: (target) => console.log "Clicked: " + target.name
    mouseUp: (target) => console.log "Released: " + target.name
    mouseEnter: (target) => console.log "Mouse entered: " + target.name
    mouseExit: (target) => console.log "Mouse exited: " + target.name

# Multiple objects as a group (works for highlights, pressure, and morph targets... but not for most other things)
@valves = @panel.getObjects ['valve_01', 'valve_02', 'valve_03']
```
#### Show and Hide Objects
```coffeescript
@engine.show() # Calls visible = false under the hood
@engine.hide() # Calls visible = true under the hood
@engine.toggle() # Calls show if not visible, and hide if visible
```

#### Call-outs (Popovers)
Popovers are helpful little text boxes that can appear over certain parts of your 3d object. When shown, the top left corner will be linked to the centroid of your targetObject.

```coffeescript
# Run this in your panel's `then()` after getting the target objects
@panel.createPopover "myPopover",
    targetObject: @valve # This was previously defined by a @panel.getObject "Valve_mesh"
    title: "Here is a Popover"
    body: "Here is a description"

# Previously in your getObject, you can toggle it on click
@valve = @panel.getObject "Valve_mesh",
    mouseDown: ()=>
        @panel.togglePopover "myPopover"

# Other methods include
@panel.showPopover "name"
@panel.hidePopover "name"
```

#### Synchronized Highlighting
You can link 2D controls to 3D objects so they highlight simultaneously.
```coffeescript
# When hovering over the 2D controlValve4, the 3D @engine mesh will also highlight
Highlight @controlValve4, @engine 
```
> **Note:** Similar to controls, when hovering over a 3d object with highlights, the 3d object will not highlight to prevent epilepsy.

#### Pressure
3D objects can show pressure just like standard symbols:
```coffeescript
# This automatically updates the mesh color based on the system pressure
@engine.pressure = Pressure.max 
```
---

### 4. Animation & Morph Targets
#### Keyframe Animations
Access animations defined in the original 3D file:
```coffeescript
anim = @panel.getAnimation "RotationLoop"
anim.play()
anim.stop()
```
> **Note:** `@panel.getAnimation` returns a THREE.js action. All methods apply.

It is common to have an animation attached to a slider to scrub. It's a bit counter-intuitive, and probably better to use morph targets if you can, but it works fine.
```coffescript
anim.time = numberOfSeconds 
anim.paused = true
anim.play()
```

#### Morph Targets
```coffeescript
# @obj.morph(amount, targetIndex)
# amount: 0 to 1
@piston.morph 0.5, 0 
```
> **Note:** In `debug: true` mode, the console will list all available morph targets and animations for your model.

#### Opacity
```coffescript
@object.material.transparent = true # Needed to ensure the material supports opacity
@object.material.opacity = 0.5 # Actually set the opacity here
```
Opacity is linked to an object's material. Several objects may share the same material... so changing the opacity of one object may change other objects accidentally. you can isolate a specific material to a specific object by cloning the material in the 'then' block.
```coffescript
@mainBody.material = @mainBody.material.clone();
```
---

### 5. Best Practices & Deployment

#### Variable Handling
* **Initialization:** Always wrap your 3D logic inside the `.then (@panel) =>` block. 
* **UI Safety:** It is best practice to hide UI controls that manipulate 3D variables until the `.then()` promise resolves to prevent errors.
* **Validation:** `getObject` returns `null` if the name is not found. Always verify your mesh names in your 3D authoring tool. Maya has been found to not export mesh names properly. Clicking on a mesh with console open in debug mode gives you the name of that mesh.

#### Deployment Workflow
3D models are significantly larger than standard SVGA assets! Make sure you compress your glb with `npx gltf-pipeline -i source/models/<your-model>.glb -o source/models/<your-model-compressed>.glb --draco.compressionLevel 10`

<br><br>

# Dynamic Drawing
It is totally possible to do dynamic drawing in SVGA. There are a handful of low-level tools available via Take, capable of creating and animating everything from simple lines and shapes to complex morphing paths and procedural geometry. These tools aren't going to be documented, since they're technically "private APIs" — code that is part of the inner workings of SVGA. If you need to do dynamic drawing, talk to Ivan.

<br><br>

# Live Sensor Data Integration
As of 2026, the SVGA tool now has the capability to connect to live data streams over the internet. Implementing this functionality is straightforward.

There is more documentation & getting started info hiding in Dropbox, in the [LBSConnect folder!](https://www.dropbox.com/scl/fi/mupf5yg49j005u1s5oxj8/LBSConnect-Documentation.pdf?rlkey=sg993bi63i3sxxfvuaq997lmr&st=zlhzsh3b&dl=0)

## Basic Setup and Usage within SVGA
**Step 1** Add `"LiveData"` to your Take list (usually as `liveData`) for any coffescript file you wish to use liveData methods in.

**Step 2** Run ```liveData.showConnectionTools()``` somewhere early on in your program. For example, in root symbol `setup()`. This puts a little button in the top right corner of the screen that allows users to enter a special access code, connect/disconnect and configure channel names.

**Step 3** It is imperative that you register channels. This is done by calling `liveData.registerSubscriberChannel channel, description` once per channel at the start of your program. You can also register publishers with `liveData.registerPublisherChannel channel, description`. Channels that publish data cannot be edited.
```
liveData.registerSubscriberChannel "speed", "Speed of the track. Should be between -1 and 1"
liveData.registerSubscriberChannel "rpm", "RPM between 0 and 1000"
liveData.registerPublisherChannel "motorSpeed", "Publishes RPM between 0 and 1000"
```
The description you write will be user-facing. It is helpful to include units and a valid range in the description so your colleagues on the back end generating the data know how to scale it.

**Receiving Live Data**  Access real data using `liveData.getChannel channel, defaultValue`. This method returns the most recent value published on the specified channel. If the user is disconnected, the default value will be returned.
```
@gauge.rotation = liveData.getChannel "speed", 0
```

`liveData.connected` will return true if the connection to LBSConnect exists.

**Sending Live Data**  Send data to physical devices using `liveData.sendChannel channel, value`. This method sends a numeric value on the specified channel ONLY if the user has been granted permission to control hardware. The user can request permission by clicking the Live Data menu in the top right, and clicking "Request Hardware Control"
```
@externalControl = Control.slider
    name: "Real motor speed"
    value: 0.5
    change: (v)=>
        liveData.sendChannel "motorSpeed", v
```
Note: If you'd like to know whether the user has hardware control or not, use the `liveData.hasHardwareControl()` method which returns true/false.

And there you go! Live data in the live schematic. Now, you need to set up the LBSConnect application which will handle generating the access codes and publish data on different channels.

## Optional URL parameters
A number of URL parameters exist to speed up development, troubleshoot, and expand the capabilities of integrated live data. URL parameters follow this format: `https://localhost:3000?key1=value1&key2=value2&flag1&flag2` etc.

**live-data-debug**
Is a flag that will print out all of the live data logs to the console. Good for debugging if expanding this feature.

**live-data-signaling-server=http://your-signaling-server.cloud:8881**
Allows you to use a different signaling server other than the default one (not any signaling server will work. It needs to be an instance of the repo [LBSSignalingServer](https://github.com/cdig/LBSSignalingServer)

**live-data-code=ABCD**
Sets the 4-digit connection code to ABCD.

**live-data-auto-connect**
Automatically presses "connect" on behalf of the user. Only useful if used in conjunction with the live-data-code parameter.

**live-data-hidden**
Hides the live data controls even if the user wants to add them.

**live-data-auto-control**
Once connected, if this flag exists, automatically presses "Request hardware control" on behalf of the user. At first, this may seem like a security risk, but remember LBSConnect still has to grant permission to requests (Though in special cases LBSConnect can be configured to auto-accept these requests, which is not to be used in any device which has even a mild safety risk. Embedded pi-screen kiosks that control physically connected relays would be a good use case for a setup like this).

## Creating a Data Stream
You will need to download **LBSConnect**. [Download from Dropbox for Apple Silicon](https://www.dropbox.com/home/CDIG%20Projects/LBSConnect) 
Unzip the folder, and double-click LBSConnect to run the program. This will connect to the server and give you a code which you can enter in your live schematic. You can add a virtual device, which you can use to simulate data while you are developing the schematic.

**LBSConnect** is a cross-platform application that acts as a translator between your physical hardware and the general internet.

LBSConnect is a NodeJS application that is meant to run on the edge computer right next to your physical system. It connects via raw TCP sockets, USB, or Ethernet to your physical sensors, PLCs, or CAN WiFi bridges. It allows you to configure those devices and translate/cherry pick data from them to publish on channels. It also provides an access code which live schematic users can enter, linking their live schematic to your channels.

Check out the very technical LBSConnect documentation for details [Technical LBSConnect Documentation](https://docs.google.com/document/d/1ryUiYE9FISbXgk05RtGJG3J9Y42I4Y-Y3ER_vBlazGg)
<br><br>

# Dynamic Chains

This guide provides a comprehensive overview of how to implement and configure **Chain 2.0** in your project.

# ⛓️ Chain Integration Guide

Follow these steps to integrate, configure, and animate physical chains or ropes within your environment.

## 🛠️ Initial Setup

### 1. Installation

Drop the `Chain.coffee` from Dropbox/StandardsAndSymbolLibraries/SVGAPlugins into your project's **source folder**.

### 2. Symbol Inclusion

In the symbol file for your chain, include `Chain` in your take definition.

```coffeescript
# Example Take definition
Take ["Ease", "Symbol", "Chain"], (HUD, Symbol, Chain) ->

```

---

## ⚙️ Configuration (in `setup()`)

### 3. Initialize the Chain

Create a variable to hold the chain state. Note that this variable is a handle for operations, not a symbol instance itself.

```coffeescript
@physicalChain = Chain @chainLinks
# @chainLinks: usually the children objects
# The order of @chainLinks determines the connection sequence

```

### 4. Set Chain Mode

Choose between a loop or a linear segment.

```coffeescript
@physicalChain.setMode 'circular' # Connects the last link back to the first
@physicalChain.setMode 'segment'  # Standard linear chain/rope

```

### 5. Global Parameters

Fine-tune the physical behavior. These settings overwrite individual link parameters.

* **Separation:** `@physicalChain.setLinkSeperation 10`
* *Note: Setting this too tight may cause unintended rotation or "jitter."*


* **Rotation Mirror:** `@physicalChain.setLinkRotationMirror false`
* *Flips the calculated angle; use this if your SVG assets appear inverted.*


* **Rotation Offset:** `@physicalChain.setLinkRotationOffset 180`
* *Adds degrees after math is calculated. Usually 0 or 180.*



### 6. Fine-Tuning Specific Links

You can override global settings for individual links if your chain is non-uniform.

```coffeescript
# Example: Make the first link longer
@physicalChain._links[0].seperation = 50 

# Example: Mirror a specific range of links
for i in [0..5]
    @physicalChain._links[i].rotationMirrored = true

```

### 7. Gravity

Gravity works best in `segment` mode.

```coffeescript
@physicalChain.setGravity 3.0 # Range: 0 to 9.81
# Recommended: Use lower values (~3) for long chains (>80 links).

```

### 8. Collision Constraints

Define circular areas that the chain must wrap around rather than pass through.

```coffeescript
@circleConstraints = []
@circleConstraints.push { x: 20, y: 18, r: 37 }
@circleConstraints.push { x: 20, y: 233, r: 37 }

@physicalChain.setCircleConstraints @circleConstraints

# Optional: Visualize constraints for debugging
@physicalChain.drawCircleConstraints(@debug)

```

---

## 🏃 Animation (in `ms()` or `tick()`)

### 9. Circular Movement

If using `circular` mode, set the surface velocity to make the chain "spin."

```coffeescript
@physicalChain.setCircularVelocity 0.5 # Usually between -1 and 1

```

### 10. Segment Movement & Attachment

If using `segment` mode, you can anchor the chain by updating specific link positions.

```coffeescript
# Anchor the start (Link 0) and end (Last Link) to objects or coordinates
@physicalChain.setLinkPos(0, targetA.x, targetA.y)
@physicalChain.setLinkPos(@chainLinks.length - 1, targetB.x, targetB.y)

```

# Particle Systems

The particle system provides a flexible way to create animated visual effects like fire, smoke, water sprays, floating icons, sparks, and more.

A particle system controls:

- Where particles spawn
- The direction and spread of movement
- Lifetime and speed
- External forces like gravity or upward drift
- How each particle visually behaves

---

## Basic Usage

Import the particle system and one or more particle types:


*IMPORTANT!! The ParticleSystem is included in SVGA, but specific particle coffee script files are not! You need to either make your own (read the docs below) or find existing ones in Standards_and_Symbol_Libraries/SVGA_Plugins/Particle_Systems*

```coffee
Take [
  "ParticleSystem", # Included in the SVGA tool by default
  "SmokeParticle", # Add into the project yourself
  "..."
], (
  ParticleSystem,
  SmokeParticle,
  ...
)->
```

In setup(), create a particle system instance:

```coffee
@fire = ParticleSystem
    shape:
        origin:
            x: 170
            y: 340
        originWidth: 175
        angle: -6
        coneWidth: 30
        radius: 100

    particle:
        type: FireParticle

        typeSpecificSettings:
            minRadius: 5
            maxRadius: 20

        count: 40

        particleLifeSeconds: 0.8
        particleLifeVarianceSeconds: 0.03

        particleSpeed: 10
        particleSpeedVariance: 5

        externalForce:
            x: 0
            y: -40

    throttle: 1
```

Start the system:

```coffee
@fire.start()
```

Stop the system:

```coffee
@fire.stop()
```

---

## Shape Configuration

The `shape` section controls where particles spawn and the direction they travel.

```coffee
shape:
    origin:
        x: 170
        y: 340

    originWidth: 175
    angle: -6
    coneWidth: 30
    radius: 100
```

### Options

| Property | Description |
|---|---|
| `origin` | Center point where particles emit from |
| `originWidth` | Width of the emitter line |
| `angle` | Direction particles travel in degrees |
| `coneWidth` | Spread angle of the emitter |
| `radius` | Used for debug visualization |

---

## Particle Configuration

The `particle` section controls particle behavior.

```coffee
particle:
    type: FireParticle

    typeSpecificSettings:
        minRadius: 5
        maxRadius: 20

    count: 40

    particleLifeSeconds: 0.8
    particleLifeVarianceSeconds: 0.03

    particleSpeed: 10
    particleSpeedVariance: 5

    externalForce:
        x: 0
        y: -40
```

### Options

| Property | Description |
|---|---|
| `type` | The particle renderer to use |
| `reverse` | true/false makes particles go to origin rather than expand outwards |
| `typeSpecificSettings` | Custom settings passed into the particle |
| `count` | Total particle pool size |
| `particleLifeSeconds` | Lifetime of each particle |
| `particleLifeVarianceSeconds` | Random variation added to lifetime |
| `particleSpeed` | Base movement speed |
| `particleSpeedVariance` | Random speed variation |
| `externalForce` | Constant positional force applied over time |

---

## Throttle

Throttle controls how many particles are active.

```coffee
throttle: 1
```

A throttle of:

| Value | Result |
|---|---|
| `1` | All particles active |
| `0.5` | Roughly half active |
| `0` | No active particles |

This is useful for dynamically scaling effects up or down without recreating the system.

Example:

```coffee
@fire.opts.throttle = 0.2
```

---

## Debug Visuals

You can render the particle emitter area for tuning effects.

```coffee
@fire.updateDebugVisuals()
```

This draws the emitter cone and spawn region.

If you animate emitter settings at runtime, call it again to refresh the visualization.

Example:

```coffee
ms: ()->
    @smoke.opts.shape.angle += 0.05
    @smoke.updateDebugVisuals()
```

---

## Example Effects

### Fire

```coffee
@fire = ParticleSystem
    shape:
        origin:
            x: 170
            y: 340
        originWidth: 175
        angle: -6
        coneWidth: 30
        radius: 100

    particle:
        type: FireParticle

        typeSpecificSettings:
            minRadius: 5
            maxRadius: 20

        count: 40

        particleLifeSeconds: 0.8
        particleLifeVarianceSeconds: 0.03

        particleSpeed: 10
        particleSpeedVariance: 5

        externalForce:
            x: 0
            y: -40

    throttle: 1
```

The negative Y external force gives the fire a natural upward draft.

---

### Water Spray

```coffee
@water = ParticleSystem
    shape:
        origin:
            x: 117
            y: 597
        originWidth: 20
        angle: 60
        coneWidth: 20
        radius: 100

    particle:
        type: WaterParticle

        typeSpecificSettings:
            turbidity: 0

        count: 40

        particleLifeSeconds: 1
        particleLifeVarianceSeconds: 0

        particleSpeed: 400
        particleSpeedVariance: 10

        externalForce:
            x: 0
            y: 460

    throttle: 1
```

Positive Y force simulates gravity pulling the water downward.

---

### Smoke

```coffee
@smoke = ParticleSystem
    shape:
        origin:
            x: 780
            y: 260
        originWidth: 10
        angle: 0
        coneWidth: 50
        radius: 100

    particle:
        type: SmokeParticle

        typeSpecificSettings:
            darkness: 0.2

        count: 40

        particleLifeSeconds: 0.8
        particleLifeVarianceSeconds: 0.03

        particleSpeed: 210
        particleSpeedVariance: 5

        externalForce:
            x: 0
            y: -40

    throttle: 1
```

---

## Creating Custom Particles

A particle type is responsible for rendering and animating an individual particle.

A particle should generally implement:

| Method | Purpose |
|---|---|
| `createElement()` | Create visual elements |
| `updateElement()` | Update visuals every frame |

Example:

```coffee
Take ["SVG", "Scope"], (SVG, Scope) ->
    Make ["HappyParticle"], (settings) ->

        Particle =
            system:
                x: 0
                y: 0
                phase: 0
                visible: true

            el: null

            createElement: () ->
                clonedElement = settings.sprite.element.cloneNode(true)
                settings.sprite.element.parentNode.appendChild clonedElement
                @el = Scope clonedElement

            updateElement: () ->
                return unless @el?

                unless @system.visible
                    @el.setAttribute "opacity", "0"
                    return

                phase = @system.phase

                @el.x = @system.x
                @el.y = @system.y
```

The particle system automatically updates:

- Position
- Lifetime phase
- Visibility state
- Travel direction
- Movement progression

Your particle renderer only needs to focus on visuals.

---

## Runtime Modification

You can modify system settings live.

Example:

```coffee
@smoke.opts.shape.angle += 1
```

Or:

```coffee
@fire.opts.throttle = 0.4
```

Changes take effect immediately.

---

## Tips

### Use External Force for Natural Motion

Examples:

| Effect | Force |
|---|---|
| Fire | Upward (`y: -40`) |
| Smoke | Slight upward drift |
| Water | Downward gravity (`y: 460`) |

---

### Use Variance for Organic Movement

Without variance, particles can feel too uniform.

Good starting values:

```coffee
particleSpeedVariance: 5
particleLifeVarianceSeconds: 0.03
```

---

### Prewarm for Continuous Effects

The system automatically prewarms active particles so effects appear fully alive immediately instead of slowly ramping up.

This works especially well for:

- Fire
- Smoke
- Steam
- Ambient effects

---

# Legacy Chains

Please refer to the chain section above for implementing chains.

This section is an incomplete compilation of standards to be used for drawing and animating chains using the example implementation “Layboy - Five Functions” simulation. 

Anyone who is trying to implement chains should be very comfortable with mimic code and tick() simulation programming.

## Performance in Firefox Desktop
It is worth mentioning that the Gecko engine that Firefox desktop suffers from performance issues when animating chains. This explains why these animations run well on Firefox iOS because Apple forces the use of the WebKit engine to enforce Privacy and Security on their devices. Animating chains(as we do them now) requires a lot of for loops/while loops to make calculations for each chain links position and where it should aim. This is an intensive process for any web engine but particularly affects the Gecko engine. For example an animation that runs at 60fps across all other browsers runs at 10fps on a browser that uses Gecko. For this reason all animations containing chains or chain-like code should be written using the `tick: (time, dt)->` function instead of the `ms: ()->`.

## Drawing Chains

Next we will cover common issues and practices with the actual drawing in Adobe Animate.

### General Drawing

It is extremely important that all of the symbols that interact with the chain are not flipped vertically or horizontally(eg. Gears), if you need to swap the orientation just rotate the object. This fixes a possible problem later on that could cause the aiming code to get confused.

### Points

Chains rely on **points** to position chain links with:

* where the chain should start at, or attach to
* the previous chain link in the chain
* where the chain should end at, or attach to

or aim the chain links at:

* a floating point we create to keep links straight
* a point on a rotating gear that is closest to a point in our link
* the next chain link in the chain

These points can be found everywhere in these animations. There are 2 points in each chain link one for each half of the link these are named `point0` and `point1`. There are points in between every gear tooth. There is also points anywhere we need align an element with another.

The starting point of a chain should be the object that is moving the chain eg. A rotating gear that the chain is attached to with a bolt, or a cylinder rod.

When inside of a symbol(a gear or a link) we follow the a naming convention starting at `point0` and increasing by 1 every time we need another. Outside of a symbol the naming can be more specific for example, a point that aligns links with the top of a gear(that are not yet supposed to be affected by the gear) can be named `topGearAimPoint`.

The origin of these points should be in the centre of it. This is an easy thing to miss when drawing and creating a symbol of new points but this will cause issues with alignment in the future.

### Naming Chain Links

The naming convention for chain links is straight forward but also extremely important. We start at **link0** and increase the number at the end by 1 each time. This naming convention is important because later on when we go to animate these with code the chain links need to be aware of their position in the chain and we use `for` loops to accomplish that.

### Chain Link Alignment

Chain links should be drawn as they would appear when the animation starts, this helps us get a feel for how long the chain should be and how many links. The actual alignment of links doesn’t particularly matter because at runtime the links will be aligned using code. That being said it is in the animators best interest to keep these chain links as close to what they will look like when the code eventually repositions them. It is impossible to get this perfect so don’t spend too much time on this.

The origin point of these chain links should be aligned with **point0** within the chain.

Points can move and can be positioned inside of an object like a cylinder rod.

### Gear Alignment and Rotation

Aligning gears will take some guessing and checking. At the moment we have not found a perfect method for aligning gears. So put the gears in the general area that they should appear on the mimic. When it comes time to code if the chain links interact in abnormal ways use the arrow keys on your keyboard to shift the gear around and test by republishing and noting how the links interact in different positions.

Rotation is similar in the guessing and checking aspect, align the teeth on the gear with the hypothetical holes in the links. This might also need to be fine tuned later on when you are coding.

## Programming Chains

Before we start actually moving these chains in a simulation there are a few functions that all chains will require.


### Aim function
This is the first function that we require. This function takes in 5 variables and aims one subject at another subject. We use this function quite a bit to get chains moving.

We use this to aim:

* at a floating point
* another chain link
* the closest point on a rotating gear
* the end of the chain or the last point

**subject** refers to the object that will be aiming, this will rotate the object from the origin point.

**subject2** refers to the object that the subject will be aiming at, the subject always aims at the origin point of this object.

**distFunction** refers to the other function that we will use to determine the distance between subject and subject2.

**tolerance** refers to the acceptable distance subject can be from being aimed at subject2.

**maxSteps** refers to how many times we aim subject at subject2, too little and the simulation will be choppy, too many and the simulation will suffer performance issues. You might have to adjust this value multiple times during the coding process.



```coffee
aim: (subject, subject2, distFunction, tolerance, maxSteps)->
  stepCount = 0
  stepSize = .5
  lastDist = dist = null
  loop
    lastDist = dist
    subject.rotation += stepSize
    dist = distFunction.call @, subject, subject2 # this calls the distFunction without breaking scope references
    return if dist < tolerance or ++stepCount >= maxSteps
    if dist > lastDist
      if stepSize is .5
        # The very first time we switch direction, don't drop the step size.
        # This accounts for the likelihood that we move in the
            # wrong direction right off the bat.
        stepSize *= -1
      else
        stepSize *= -.5
```

### Link Distance

Link distance takes in two links and gets their global position, this is important because the position values of a symbol within another symbol are relative to the symbol not the canvas. This is designed specifically to work only with chains and chain links.

The reason for having `linkA.point1` in this function is that we want `linkA` to aim at the origin point of `linkB` but both of their origin points are at the position that `point0` would be inside of the chain link. So instead we use the global position of `point1` because in the drawing and simulation the origin point of `linkB` and `point1` will overlap each other.

```coffee
linkDistance: (linkA, linkB)->
      
	[point0X, point0Y] = @toGlobal linkA.point1, true
	[point1X, point1Y] = @toGlobal linkB, true
	@getDistance point0X, point0Y, point1X, point1Y
```

### Dist Distance

This function is used in the exact same way as linkDistance only it isn’t specific to chain links. This can be used anywhere you need to know the distance between two objects origin points. Most of the time you won’t personally have to use this function with chains, it comes bundled in our must have functions because another function uses it.

```coffee
distDistance: (obj, obj2)->

	[point0X, point0Y] = @toGlobal obj, true
	[point1X, point1Y] = @toGlobal obj2, true
	@getDistance point0X, point0Y, point1X, point1Y
```

### Get Distance

Get distance takes in 2 coordinate X and Y's and returns the length of the diagonal line between those two points.

```coffee
getDistance: (x1, y1, x2, y2)->
  dx = x1 - x2
  dy = y1 - y2
  return Math.sqrt dx*dx + dy*dy
```

### Closest Point

Closest point does exactly as advertised. It takes in two values.

**elements** which is a list of elements.
**toElement** which is the element you want to compare against.

The main usage of this function is for determining which point on a rotating gear a link should aim at. We provide this function an array of all of the points on a gear and iterate through them to see which one is closest to the `toElement` that we provide which is in our case is always a links `point1`.

```coffee
closestPoint: (elements, toElement)->
  closestDistance = Infinity
  closestElement
  
  for i in elements
    fromElement = i
    distance = @distDistance toElement, fromElement
    
    if distance < closestDistance
      closestElement  = fromElement
      closestDistance = distance
    
  return closestElement
```

### To Global

To global returns a subjects origin point. You may have noticed this function in the `linkDistance` and the `distDistance` functions. This is the function that actually calculates position relative to the canvas. This function will be used in a lot of places for example to position one link on on top of the previous links `point1`. This function returns an array of the X  coordinate at position 0 and the Y coordinate at position 1.

```coffee
toGlobal: (subject, invertY)->
  pointX = subject.x
  pointY = subject.y

  yFactor = if invertY then -1 else 1

  while subject.parent isnt @
    parent = subject.parent
    angle = parent.rotation * Math.PI/180
    _pointX = parent.x + pointX * Math.cos(angle) + pointY * Math.sin(angle) * yFactor
    pointY = parent.y + pointX * Math.sin(angle) + pointY * Math.cos(angle)
    pointX = _pointX
    subject = parent

  [pointX, pointY]
```

## Simulation examples

Now we can get into the usage of these functions in the context of a simulation, I will be referencing the “Layboy - Five Functions” simulation quite a bit for added context in a working example. Having the code/running simulation as a reference is encouraged. I will only be referencing code for one of the two chains in this simulation.

### Variables

First let’s take a look at the top level variables we define to get these chains to work. When starting out you will not need to have all of these variables defined, and it will be a case by case basis on which ones you will need.

Line 20 root.coffee:
```coffee
linkA: null
linkB: null
gearRotation: 520
gearDefPos: 0
leftGearDefPos: 0
linkPointDistanceY: 0
linkPointDistanceX: 0
link: null
linkArr: []
linkArrLeft: []
linkArrRot: []
linkArrRotLeft: []
controlRodReferenceX: 0
```

### Chain Loop

The only variable out of that list we will be using right off the bat is linkA. We will use this in a new function we define as `chainLoop: ()->` this function doesn’t take any arguments and will be the browser intensive part of our chain simulation. I will provide the full function that is needed for this chain to work, after I will explain each parts significance. It is worth noting that this is one of the functions that you might need to duplicate if you have more than one chain.

Line 868 root.coffee:
```coffee
chainLoop: ()->
  list = [@rightGear.point0, @rightGear.point1, @rightGear.point2, @rightGear.point3, @rightGear.point4, @rightGear.point5, @rightGear.point6, @rightGear.point7, @rightGear.point8, @rightGear.point9, @rightGear.point10, @rightGear.point11, @rightGear.point12, @rightGear.point13, @rightGear.point14, @rightGear.point15]
  
  for i in [0..15]
    linkA = "link#{i}"
    lastLink = "link#{i - 1}"
    @setupChain(i, linkA, lastLink)

  for i in [16..44]
    linkA = "link#{i}"
    lastLink = "link#{i - 1}"
    
    @setupChain(i, linkA, lastLink)
    
    closest = @closestPoint list, @rightChain[linkA].point1

    if @rightGear.x > ((@toGlobal(@rightChain[linkA].point1, false)[0])) and @rightGear.y > ((@toGlobal(@rightChain[linkA].point1, false)[1]) - 5) and i != 44
      @aim @rightChain[linkA], closest, @linkDistance, 0.2, 20
      
    else if @rightGear.x < ((@toGlobal(@rightChain[linkA].point1, false)[0])) and @rightGear.y > ((@toGlobal(@rightChain[linkA].point1, false)[1])) and i != 44
      @aim @rightChain[linkA], @topGearAimPoint, @linkDistance, 0.2, 20
      
    else if @rightGear.y < ((@toGlobal(@rightChain[linkA].point1, false)[1])) and @rightGear.x > ((@toGlobal(@rightChain[linkA].point1, false)[0])) and i != 44 
      @aim @rightChain[linkA], @rightChain.link44.point0, @linkDistance, 0.2, 20
```

At the very top of this for loop we define a list, this list will eventually be the list that we plug into our `closest` function to determine which gear point is the closest to each link.

Slightly lower you will notice two separate `for` loops. The first addresses link0 until link15 and the second addresses link16 until link44. The first loop runs a function called `setupChain()` and assigns some values to be used in that function using string interpolation. LinkA refers to the link that the for loop iteration is on and lastLink refers to the previous link. This `setupChain()` function does the low performance impact positioning part of our code and will be covered soon. The reason for why we are handling these two sets of links differently is because the first `for` loop of links rotation will never be affected by the gear in this animation, so therefor we don’t need to waste computation power on them. Splitting these is not required but this will come in handy if you have a ton of links.

The second loop is where we implement our aiming functions for the chain links that are, and eventually will be affected by the cylinders movement. First we do our positioning code the same as the first loop and then we grab the closest gear point using our `closestPoint` function and assign it to a variable called `closest`. Notice that we are using `point1` in our `closestPoint` function because that is the point that will reach the gear first. Also notice that we access our current link like this `@rightChain[linkA]`, since `linkA` is a variable this is the only way we can reference a symbol inside of another using a CoffeeScript variable. Slightly lower we have a bunch of `else if` statements, this is where we begin to tell the chain links what they should be aiming at. The first `if` handles chain links that are being aimed at the rotating gear, if you have the simulation open this is the top left quadrant of the gear. To tell the links they are in that quadrant we use the `toGlobal` function to get the current links `point1` position. We also use the X and Y values of our `rightGear` paired with less than or greater than operators. We use `and` statements to cover the X direction, the Y direction and any other conditions we need met. You will notice that sometimes we might need to subtract or add to these coordinate values, this is something that you will have to feel out depending on how you’re chain is reacting. We do not include `link44`(our last link in the chain) because it is easier to feel out whether the chain links are properly aligned or if they are visually off when the chain starts moving. Inside of this statement we use our `aim` function which takes our current link, the value returned from closest, our `linkDistance` function, a value for `tolerance`, and the `maxSteps`. This handles all of our chains in the top left quadrant. The next statement handles the chain links that have not yet reached the gear, this is done using a floating point that I mentioned earlier in the drawing portion. It uses the same statement logic but the only difference is instead of `closest` we are aiming at `topGearAimPoint`. You can think of this as the links in the top right quadrant up until the cylinder. The last statement targets chain links that have reached the end of the gear. We aim these chain links at the last chain link(`link44`) which is pinned to the end. The reason we aim at the last link instead of the next link is because this helps keep our links straight when  we are reversing the chain. You can also use the next chain in the link depending on your use case.

### Setup Chain

This brings us to that `setupChain` function that we mentioned. Like `chainLoop` this will also need to be duplicated if you have more than one chain. This function makes sure each link rests properly on the previous.

Line 831 root.coffee:
```coffee
setupChain: (i, linkA, lastLink)->
  if i != 0 and i != 44
    @rightChain[linkA].x = @toGlobal(@rightChain[lastLink].point1, false)[0] - @rightChain.x
    @rightChain[linkA].y = @toGlobal(@rightChain[lastLink].point1, false)[1] - @rightChain.y
  else if i == 44
    @linkPointDistanceY = @toGlobal(@rightChain[linkA].point0, false)[1] - @toGlobal(@rightChain[linkA].point1)[1]
    @linkPointDistanceX = @toGlobal(@rightChain[linkA].point0, false)[0] - @toGlobal(@rightChain[linkA].point1)[0]
    @rightChain[linkA].y = @toGlobal(@rightChain.rightAnchor.rightAnchorAimPoint, false)[1] - @rightChain.y + @linkPointDistanceY
    @rightChain[linkA].x = @toGlobal(@rightChain.rightAnchor.rightAnchorAimPoint, false)[0] - @rightChain.x + @linkPointDistanceX
```

This function takes in 3 arguments, our current iteration numerical value, our current link, and the previous link. We have two statements in this function that address all of the links 1 until 43, and another that addresses just link 44. You might notice that 0 is absent from this function. We address this in a different function called `setupAnchors` later. The first statement sets the X and Y value of our current link to the position of the previous links `point1`. To get the proper position of this we grab the global value of the last link with `toGlobal` and subtract the X or Y value of the parent object it is inside(in this case `rightChain`). In the next statement we do a very similar process only this time it is for the last link. The only difference is that this is meant to pin the last link to the anchor point at the end. The anchor point is another one of those points that were mentioned earlier, it sits within the brown anchors that reset on the `tableMimic` symbol. First thing to do is to define a few variables `linkPointDistanceY` and `linkPointDistanceX`, these variables use `toGlobal` to calculate the distance between `point0` and `point1` within our link. They are also variables we define before the setup in our `root.coffee`. Once we have those values the process is exactly the same as the first statement. We use `toGlobal` to get the X and Y values of `rightAnchorAimPoint`, subtract the parent X or Y, and finally add the two variables we created to each respective position.

### Setup Anchors

This brings us to the `setupAnchors` function which handles all of the other chain related anchors and our `link0` position. It is worth noting that this function will change depending on your use case and that this is just the setup for this specific situation.

Line 817 root.coffee:
```coffee
setupAnchors: ()->  
  @rightChain.link0.x = @toGlobal(@tableLiftMimicCylinder.rod.pointRod, false)[0] - @rightChain.x
  @rightChain.link0.y = @toGlobal(@tableLiftMimicCylinder.rod.pointRod, false)[1] - @rightChain.y
  
  @rightChain.rightAnchor.x = @toGlobal(@tableMimic.rightAnchorPoint, false)[0] - @rightChain.x
  @rightChain.rightAnchor.y = @toGlobal(@tableMimic.rightAnchorPoint, false)[1] - @rightChain.y
```

The first step is setting our `link0` positions. Again we use `toGlobal` to find the X and Y values for a point called `pointRod` within the `tableLiftMimicCylinder` and subtract the chain X and Y. Next we set the positions of our anchor which is nested within the `rightChain` symbol. The origin point of this anchor is at the bottom centre. We use a point nested inside of the `tableMimic` to position this at its proper point. In this case it is straight down from where the chain leaves the gear.

### Save Chain

The last but not least function we need to create for this is specifically for saving chain positions and rotations. The reason we need to do this is for reset button in the simulation. If we did not have this it would leave the chain links in their current position and rotation instead of resetting them to the beginning of the simulation.

Line 853 root.coffee:
```coffee
saveChain: ()->
  for i in [0..44]
    link = "link#{i}"
    @linkArr.push(@toGlobal(@rightChain[link], false))
    @linkArrRot.push(@rightChain[link].rotation)
```

First we define two top level variables above our setup in `root.coffee` these being `linkArr` and `linkArrRot`. These variables store an array of all of our positions and rotations at the start of the simulation. The process for this is pretty simple just use a for loop to iterate through all of your links in the chain. Set a variable for the `link` using string interpolation. Push the global value of the links positions using `toGlobal`. It is worth noting that `toGlobal` returns an array itself so we are just nesting arrays within `linkArr`. The rotation is even easier we just push the single value of the links rotation, no need for extra functions.

### Calling These Functions

Now let’s string together all of these functions. Starting with the chain code in the `setup` function.

Line 129 root.coffee:
```coffee
@gearDefPos = @rightGear.rotation

@topGearAimPoint.alpha = 0

for i in [0..15]
	@rightGear["point#{i}"].alpha = 0
	
@setupAnchors()

for i in [0..44]
	link = "link#{i}"
	lastLink = "link#{i - 1}"
	@setupChain(i, link, lastLink)
	
	@chainLoop()
	
@saveChain()
```

First we set a variable called `gearDefPos` which is defined as a top level variable outside of the setup function. Next we set a few symbols to invisible with `.alpha`, you will notice that we are using the exact same string interpolation method to set the alpha of the points in between the gears teeth to save time. Third we run our `setupAnchors` function that we looked over earlier to reposition `link0` and and our anchor point at the end of the chain. Next we do an initial `for` loop that iterates through all of of our chain links to set them up for when the simulation loads. In this loop we define our two variables `link` and `lastLink` like before and run our `setupChain` just like before. The last step of this loop is to run our `chainLoop` function. It is very important that the `setupChain` function is run first to make sure the positions are correct before aiming. The final step in our `setup` function is to save the chain positions and rotations using our `saveChain` function.

### Tick

Next let’s look at the chain code inside of `tick`.

Line 184 root.coffee:
```coffee
@tableLiftMimicCylinder.update(@cylinderTableT.getDisplacement())
@tableMimic.update(@cylinderTableT.getDisplacement())
@rightGear.rotation = (@cylinderTableT.getDisplacement() + @gearDefPos) * @gearRotation * -1

@setupAnchors()

@chainLoop()
```

First we do our updates to the movement of the actual mimic. Next we set `gearRotation` as a top level variable before the `setup` function. After we use that value with help from the `getDisplacement` of our cylinder and our `gearDefPos` from earlier to set the rotation. The number for `gearRotation` is `520` in this example but you will have to guess and check this value to make sure it is rotating at the proper speed for the chain in your own implementations. Another thing we do every `tick` is call our `setupAnchors` function and our `chainLoop` function to make sure positions and rotations are recalculated.

Lastly we have to handle the resetting of the chain, this code might change positions for other chain implementations. For this example it is within the `stage0` function which is called every time the reset button is pressed.

Line 547 root.coffee:
```coffee
for i in [0..44]
    link = "link#{i}"
    @rightChain[link].x = @linkArr[i][0] - @rightChain.x
    @rightChain[link].y = @linkArr[i][1] - @rightChain.y
    @rightChain[link].rotation = @linkArrRot[i]

```

We set a variable for our link with string interpolation within another `for` loop. Then we set the X and Y positions of our links, which if you remember are arrays within arrays so we have to go 2 levels deep to access these values. The X is at position 0 and the Y at position 1. We also have to subtract our `rightChain` positions to get the link to the proper global coordinate. The last step is to set the rotation which is not affected by the global positioning so just grab that value.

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
One of the preprocessing steps in cd-core replaces text strings with various shortened versions, including "FILL" with "F", "STROKE" with "S", "LAYER" or "Layer" with L and so forth. This is done to normalize the output from Animate. If you're trying to put some text in your SVG that includes the letters "FILL" (all caps), you'll need to spell it "fill" (lowercase) and then use `SVG.attrs` to set the element to `style: "text-transform: uppercase"`.

Or you can break it apart into letters - that works too.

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
### SVGA v4.1 Developer Documentation

---

**THIS IS A WORK IN PROGRESS**

---

This page is a technical reference for everything in SVGA. Do a "find on page" in your browser to quickly look things up. If something is missing, let me know!

<br>

* [Files & Folders](#files--folders)
  * [Project Structure](#project-structure)
  * [config.coffee](#config-coffee)
* [Features](#features)
  * [Dev Mode](#dev-mode)
  * [HUD](#hud)
* [Deployment Requirements](#deployment-requirements)
  * [Recommendations](#additional-recommendations)
  * [Performance Tips](#performance-tips)
* [Symbols](#symbols)
* [Scopes](#scopes)
* [Tips & Warnings](#tips-warnings)


<br><br>

# Files & Folders

<br>

### Project Structure
To get started with a new or existing SVGA, follow the [Content Lifecycle](https://github.com/cdig/lunchboxsessions/wiki/Content-Lifecycle) docs.

Inside your SVGA project folder, you'll find a bunch of different files and subfolders, depending on which `cdig` commands you've run. Here are the files and folders you'll be working with directly:

* The `source` folder is where you'll build your animation.
  * The only stuff that should go inside the `source` folder is stuff that's actually used by the SVGA.
  * Files like `my-symbol-OLD-VERSION.coffee` or `notes.txt` should be stored in the `resources` folder, not the `source` folder.
* The `resources` folder is where you'll put files that are related to the production of your animation, but aren't actually used in the animation itself.

Here's a list of all the files that might appear, with brief details about what they do:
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

<br>

### config.coffee

The `source/config.coffee` file gives you high-level control over some of the systems in SVGA. Here are the properties you can customize.

#### background
* `true` will show the Background slider in the settings panel, allowing the user to adjust the background color. The default will be a blue-tinted light grey, or whatever setting was last used on this computer.
* `false` will make the background color transparent, which is useful for simple animations embedded into a cd-module.
  * For obvious reasons, this causes problems when you're using [BackgroundCover](#backgroundcover) elements.
* You can also use a CSS color string, like `"#0063be"`.

#### settings
* `true` will show the settings button
* `false` will hide the settings button, which is desirable for simple animations embedded into a cd-module

#### nav
* `true` will allow the user to navigate the graphic using the mouse, keyboard, and touch.
* `false` disables navigation.
  * When embedded into a cd-module, this property is ignored and `false` is always used.

#### meta
The meta property contains two sub-properties, which together let you add metadata to be displayed in the settings panel. Both of these sub-properties are arrays of strings, where each string is a line of text. The reason we use arrays is because SVG can't do text wrapping, so instead you get to specify how your text should wrap.

* `title` is the title of this animation.
* `info` is the any additional info you'd like to include, such as a drawing number for reference, or a revision date or number.

#### controlPanel
This property isn't included in the new project defaults, though it'll show up in older projects. The control panel is now a lot more intelligent — it'll try a bunch of different layouts and orientations, and pick whichever one will make your content render the largest. Please don't use this config property any more. If you do feel like you need to use it, talk to me first.

For reference...
* `vertical` is an optional boolean that forces the control panel into one of its two orientation modes. When unset, the system decides intelligently based on the shape of the content and available space.
* `x` and `y` set the position of the control panel. There are known issues if these properties are set. (For example, the [popover](#popover) control will not work if these are set).

#### Config When Embedding
If you're embedding your SVGA into a cd-module, the `x-` attributes you add to your `<object>` tag override those specified in the config file. For more info, see the cd-module docs on [SVGA Configuration](https://github.com/cdig/cd-module/wiki#svga-configuration).

#### Custom Config
You can add your own custom variables to the config file:

```coffee
quality: "superb"
```

To access them in your animation, you'll need to add `Mode` to your Takes. Then, in your code, you can say:

```coffee
customQuality = Mode.get "quality"
console.log customQuality # "superb"
```

You can use this to pass in any primitive value (string, number, boolean), or a nested object containing primitives. Arrays aren't supported yet, but if you need them just ask.

You can also pass these values in via the HTML where your SVGA is loaded. For instructions on that, [see here](https://github.com/cdig/lunchboxsessions/wiki/Module-Embedded-Content). If you pass in a numeric value via HTML, you might need to convert it from a string to a number. Here's the recommended way to do that (note the `+` operator in front of the call to `Mode`, which forces a conversion to number.):

```html
<object data="animations/my-svga.min.html" x-power-level="9001"></object>
```

```coffee
powerLevel = +Mode.get "power-level"
```

In HTML, the naming convention for custom attributes is `x-lowercase-with-dashes`. You must have the `x-` prefix in your HTML, and you must _not_ have it in your coffee code when calling `Mode.get`.

`Mode.get` will load from the HTML first, and then fall back to the config.coffee file second. If neither match, the value will be `undefined`.


<br><br>

# Features

<br>

### Dev Mode
Dev mode can be activated in several ways:
* When the URL contains a port (eg: `localhost:3000`)
* When a `?dev=true` query param is added to the URL.
* When `window.config.dev` is set to `true`
  * Please don't do this. It's only for advanced debugging.

There are a few special features available in dev mode:
* The [HUD](#hud).
* Symbol names and scope IDs will be shown in the web inspector elements view.

<br>

### HUD
>```coffee
>Take "HUD", (HUD)->
>```
The HUD is a little display in the top left corner that makes it easy to see live-updating information about your animation, perfect for debugging.

In the example below, `powerLevel` is a number that just keeps climbing up and up. We can keep an eye on it (to see if it gets over 9000, perhaps) using the HUD:

```coffee
# In your animation update code
powerLevel++

HUD "Power Level": powerLevel
```

When we call `HUD`, we feed it a name (`"Power Level"`) and a value to show next to that name (whatever is currently stored in the `powerLevel` variable).

You can set multiple values like this:

```coffee
HUD "Shields": shieldPower
HUD "Phasors": phasorPower
HUD "Speed": warpPower
```

In addition to your custom values, two values are always displayed: Nodes and FPS.

#### Nodes
The Nodes count gives you a _rough_ indication of how complex your SVG graphic is, by counting the number of distinct elements are present in the element hierarchy. The more nodes you have, the more likely it is you'll have a performance problem. Of course, it's possible to have a low node count and still run into performance problems (eg. from gradients, transparencies).

#### FPS
This shows you how quickly or slowly your animation is running.


<br><br>

# Deployment Requirements
Here are the technical requirements your SVGA needs to follow in order to be fit for deployment.

Please don't wait until you've finished building your animation to check this stuff.

Remember, these requirements are determined based on the needs of our most disadvantaged users — people with low-end devices, people in countries with unreliable internet, people with poor eyesight or who have trouble with fine motor skills, people with limited access to computers or who are unfamiliar with technology.

<br>

#### File Size
> No deployed SVGA may be larger than 800kb.

#### Performance
> No deployed SVGA may drop below 5 FPS on the office iPad.

#### Touch Affordance
> All touchable things must be obviously touchable. [More info](#restrictions-on-touch-input).

#### Touch Size
> No touchable thing may have a tap area smaller than 44 pixels on any axis. [More info](#restrictions-on-touch-input).

<br>

### Recommendations
In addition to the above hard requirements, here are a few things to check or do just before you put a fork in your SVGA.

1. Spend a bit of time playing with your SVGA on the iPad, on your iPhone, and on the Windows touchscreen — the way they each work is quite a bit different. Your SVGA should be as easy to figure out when using touch as it is when using a mouse.
1. Remove your `console.log` statements. They have a slight performance cost, and they make it harder for Ivan to work on other systems in and around your content.

<br>

### Tips

Here are some things that are known to be slow, many of which will also bloat up your SVG file and push you over that 800kb limit.

* Excessive geometric detail
  * Keep your GA graphics simple. Don't draw lots of little fiddly bits. Just convey the overall shape.
  * If you've made a lot of edits to a shape, it probably has a lot of useless vertices, which will slow down your animation. Clean up your drawings by removing those verts, or by finding ways to avoid them in the first place, or by doing a clean redraw of a shape you poked-and-prodded into existence.
* Transparencies
  * Avoid these entirely. Find ways to depict the same imagery but using only opaque shapes.
* Gradients
  * ...though we don't know if it's the number of gradients, or the number of pixels covered by gradient.
  * Our new art style uses gradients sparingly, so this is largely a solved problem.
* The Way Flash Exports Stuff
  * Flash splits shapes into a stroke shape and a fill shape, so you end up with twice as much geometry data.
  * Flash includes a lot of random garbage data — I strip out as much as I can, but there's some unused stuff that I can't remove since I can't tell that it's safe to remove it.
  * Flash wraps text elements with clip paths.
  * All of this is done so that the SVG more closely matches the graphic you drew in Flash (since you can draw stuff in Flash that can't be naturally represented in an SVG).
  * I put a lot of work into making SVGA fix these issues automatically, but I can only do so much. Future tools will be better (and we won't have to deal with Flash weirdness).


<br><br>

# Symbols

A **Symbol** is the code that describes how one kind of element in your scene should behave. They're meant to be reusable, applying to many graphics within a single SVGA and easily copied from one SVGA to another.

<br>

### Creating A Symbol
1. Create a new coffee file in your `source` folder.
1. Copy-paste the contents of the [default template symbol](https://github.com/cdig/svga-starter/blob/v4-1/dist/source/symbol.coffee).
1. Replace the `"SYMBOL_NAME"` string with the name of your symbol. It should be consistent with your coffee file name.

    * coffee file: `my-symbol.coffee`
    * symbol name: `"MySymbol"`

<br>

### Instance Names
After the Symbol name, you'll see an array.
```coffee
Symbol "MySymbol", [], (element)->
```
Here's where you put your instance names. These are the IDs of elements in the SVG that should become instances of this symbol. Those IDs come from the instance names you added in Flash. Here's an example of a Cylinder symbol with two instances:
```coffee
Symbol "Cylinder", ["leftCylinder", "rightCylinder"], (element)->
```

If you have more than one graphic element with the same instance name in Flash, they'll all be matched to this Symbol.
(**Advanced:** If any of them are siblings, they'll be given slightly tweaked scope IDs so that they each have a unique ID.)

<br>

### Built-in Symbols
SVGA includes a few built-in symbols. These will be automatically paired up with elements in your SVG.

#### HydraulicLine
This Symbol will automatically match any element with `"Line"` in the instance name.

HydraulicLine instances start out with a default pressure of 0, and automatically turn black in schematic mode by setting `@pressure = Pressure.black`. It's up to you to set them back to the desired color once the SVGA returns to animate mode.

Also, be sure to take heed of the [HydraulicLine Warning](#hydraulicline-warning).

#### HydraulicField
This Symbol will automatically match any element with `"Field"` in the instance name.

HydraulicField instances start out with a default pressure of 0, and automatically turn white in schematic mode by setting `@pressure = Pressure.white`. It's up to you to set them back to the desired color once the SVGA returns to animate mode.

#### Labels
This Symbol will automatically match the element with the `"labelsContainer"` instance name, if it exists.

It adds [Reactions](Action-Reaction) that show and hide the element when labels are toggled on and off. It will also dynamically change the text color of labels based on the background color, to preserve contrast.

#### BackgroundCover
This Symbol matches any elements with the `"BackgroundCover"` instance name.

It will automatically set their fill color to match the background, allowing them to be used like a mask. Beware that these elements will be transparent if the [background config option](#background) is set to `false`.

<br>

### Default Scope
When an element in your SVG doesn't match any Symbol, it'll be given a **Default Scope** and a default instance name, something like `"child0"`. A Default Scope acts just like any other scope.
```coffee
@child0.x = 20
@child1.fill = "red"
```


<br><br>

# Scopes

A **Scope** is an object that represents a single instance of a [Symbol](#symbols), tightly connected with a single graphic element in the SVG. It provides handy functions for manipulating the instance, and holds on to instance-specific data.

For reference, here's a Symbol definition with quick comments about the Scope. Detailed reference to follow.

```coffee
Take ["Symbol"], (Symbol)->
  Symbol "SymbolName", ["elementID", "otherElementID"], (element)->

    # Standard Practice: properties at the top, functions down below

    pos: 0       # You can add as many properties as you want.
    defPos: 0    # Remember to use colon, not equals.

    # Standard Practice: the setup function comes before other functions

    setup: ()->  # `setup` is a Hook Function provided by SVGA.
      @reset()   # It's safe to refer to stuff defined above AND below.

    reset: ()->
      @setPos @defPos

    setPos: (value)->
      @pos = value        # This is how you update a scope property.
      for c in @children  # `children` is a Magic Property.
        c.update()        # Call update() on each child scope.
```

<br>

### Hook Functions
There are a few special names you can use when declaring a function on the scope. The SVG Activity framework will call these functions in particular circumstances, if they exist. We refer to these functions as "hooks" because they let you _attach_ some custom code to a particular part of the framework, kinda like the framework has little hooks that you can hang your code from. To use these hooks, just create a scope function with the correct name. See `setup: ()->` in the example above. All of these are totally optional — you don't need to use any of them.

| Name | What It Does |
|------- |------- |
| [animate](#animate) | Called every frame while the SVGA is in animateMode. |
| animateMode | Called once when the animation enters animateMode. |
| schematicMode | Called once when the animation enters schematicMode. |
| [setup](#setup) | Called once when the animation is first being initialized. |
| [tick](#tick) | Called every frame, with options to turn it off and on. |

<br>

#### @animate
```coffee
animate: (time, dt)->
```
Called every frame while the SVGA is in animateMode. The function will be given 2 arguments: The time in seconds since the SVGA entered animateMode, and the dt (delta time) since the previous frame. You can use these arguments to do time-based animation, as opposed to frame-based animation.

For a more advanced note about `animate`, see the subsection below named [Don't Try This At Home](#dont-try-this-at-home), since it applies to both `animate` and `tick`.

#### @setup
```coffee
setup: ()->
```
Children will be setup before their parents. Therefore, it's safe to refer to your children, but not your parents.

#### @tick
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

**Well, most. There are exceptions, but you won't encounter them until you get into some more [advanced topics](#okay-but-why-have-scope-at-all).*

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

#### @align
This property lets you set text alignment, like so: `@align = "center"`. Valid values are `"left"`, `"center"`, and `"right"`. Like the [text](#text) property, this only works if the current element contains a `<text>` or `<tspan>`.

#### @alpha
You can use numbers: `@alpha = 0.5`. You can use booleans: `@alpha = false` is the same as `@alpha = 0`, and `@alpha = true` is the same as `@alpha = 1`. When you read the value, it'll always be a number, but because of [truthy](https://developer.mozilla.org/en-US/docs/Glossary/Truthy)/[falsy](https://developer.mozilla.org/en-US/docs/Glossary/Falsy) this is probably fine for all common use cases (eg: you can say `if @alpha`, you don't need to say `if @alpha > 0`). When the alpha value is 0, the element will be automatically removed from the DOM, and then reinserted when the value is non-zero. This *probably* has a net-positive effect on performance (it depends how often you're doing it, since there's a small cost each time).

#### @children
An array of child scopes inside the current scope. You shouldn't ever make changes to this array, but it's fine to loop over it and do something with each child.

```coffee
# Move all the children to x=0
for child in @children
  child.x = 0
```

#### @dash
The `dash` function sets a dashed pattern on any lines in this scope.
```coffee
@dash.pilot() # Set a pilot line pattern
@dash.manifold() # Set a manifold line pattern
@dash "3 4 5 6" # Set a custom dash pattern
```

#### @debug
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

#### @element
A reference to the SVG DOM element that this scope was matched/created with. It's highly recommended that you *never* do anything using this property, since reading or writing the DOM is a major source of cross-browser and performance problems. If you have a situation where you need direct access to the element for a scope, talk to Ivan and he'll point you to the right tool to use or, if you need to do something especially crazy, get you started with the [advanced tools](SVG).

#### @fill
Set/get the fill color. Be sure to take heed of the [HydraulicLine Warning](#hydraulicline-warning).
```coffee
@fill = "#F00"
```

#### @hide
```coffee
@hide 1
```
`@hide` is a function that runs a fade-out animation on the element, taking it from the current alpha down to 0. The default duration is 1 second, but a custom duration can be given as an argument.

#### @id
A cleaned-up version of the instance name, or a dynamically generated name if this element wasn't given an instance name in Flash. If two (or more) siblings have the same instance name, we'll add an incrementing number to the end of the ID, so that each sibling has its own ID.
```coffee
console.log @id
```
The [DOM `SCOPE` attribute](#dom) is the ID, making it easy to tell which scope corresponds with which element.


#### @initialHeight
See initialWidth:

#### @initialWidth
This gives you the width of the element, as it was when the animation first started. Unlike the `width` value in Flash, the `initialWidth` value is not updated as you transform the element and its children.
```coffee
console.log @initialWidth
console.log @initialHeight
@scaleX = 2
console.log @initialWidth # Same as before
```
The reason that this value is not updated is that computing the size of an element requires either reading from the DOM (which is slow) or doing matrix math (which is hard).

#### @linearGradient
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

#### @parent
The parent scope contains this scope as a child. Be careful using @parent, since parents are initialized after children. Thus, using @parent inside the setup hook function is probably dangerous. In normal situations (see note under [@root](#-root)), if you call @parent.parent.parent.parent... eventually you'll reach the @root. @root.parent is null, so be careful.

```coffee
@x = @defPos + @parent.spacing
```

#### @pressure
Set the fill or stroke color (depending on the Symbol) based on a standard [[Pressure]] number. When read, gives the most recently used pressure value.

```coffee
@pressure = Pressure.min
```

Take heed of the [HydraulicLine Warning](#hydraulicline-warning)

#### @radialGradient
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

**Gotchas:** If you put a gradient on an element, and the element disappears, it might be because the element had 0 width or 0 height (eg: a perfectly vertical or horizontal line). If this happens, you'll need to get Ivan's help. There's totally a workaround for this, but it's a bit complicated.

**Advanced:** The radial gradient isn't actually a oval — it's a conic (remember high school math?) — and there are additional properties you can set to manipulate the angle of the cone as it intersects with the plane of your element, creating parabolic gradients of varying steepness. This is super advanced, and if you want to do this you should talk to Ivan, but it's totally possible just by specifying the right properties when calling the radialGradient function.

#### @root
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

#### @scale
Sets the value for both scaleX and scaleY to the given value. When read, gives the average of scaleX and scaleY.

```coffee
@scale = 0.5
```

#### @scaleX
Horizontal scale. Scaling is *local* to the coordinate space of the element, so if you rotate the element, the scale direction will rotate as well.
```coffee
@scaleX = 2
```

#### @scaleY
Vertical scale. Scaling is *local* to the coordinate space of the element, so if you rotate the element, the scale direction will rotate as well.
```coffee
@scaleY = 1/@scaleX # Squash & stretch anyone?
```

#### @show
```coffee
@show 1
```
`@show` is a function that runs a fade-in animation on the element, taking it from the current alpha up to 1. The default duration is 1 second, but a custom duration can be given as an argument.

#### @stroke
Set/get the fill color. Be sure to take heed of the [HydraulicLine Warning](#hydraulicline-warning).
```coffee
@stroke = "#FFF"
```

#### @text
If this scope's element contains a `<text>` or `<tspan>` element, this property will let you set the text content of that element. Just place some text inside the text field before exporting the SVG.
```coffee
@text = "I am Excellent!"
```

See also: [align](#align)

#### @x
Horizontal position of the element within the *parent's* coordinate space. Note the difference between this and the scale properties, which work on the *local* coordinate space. The difference being that scale is affected by the element's rotation, position is not.
```coffee
@x = 10
```

#### @y
Vertical position of the element within the *parent's* coordinate space. Note the difference between this and the scale properties, which work on the *local* coordinate space. The difference being that scale is affected by the element's rotation, position is not.
```coffee
@y += @speed
```


<br><br>

# Tips & Warnings
This is a bit of a grab bag section. Sorry?

<br>

### HydraulicLine Warning
Setting @stroke or @fill on a HydraulicLine will break @pressure. This is because @pressure has to do some fancy crap to make both connection nodes (which are fills) and the lines themselves (which are strokes) work properly.

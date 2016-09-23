> ### Power -------••• Ease
>```coffee
>Take "FlowArrows", (FlowArrows)->
>```

The FlowArrows tool works very much like it did before. You bake your lines in Flash, and paste the result into your Symbol code. In v3, the setup code has been simplified a fair bit, so make sure you're using the new v3 BakeLines tool. Existing animations' baked lines data will be automatically revised during the [v2-to-v3 upgrade](v2-to-v3-Upgrade-Guide).

Here's an example of creating and using flow arrows.
```coffee
@arrows = FlowArrows @line, {x:0,y:0},{x:0,y:100},{x:50,y:0},{x:50,y:100}

Control.slider name: "Pressure", change: (v)=> @arrows.pressure = v * 100
Control.slider name: "Flow",     change: (v)=> @arrows.flow = v
Control.slider name: "Volume",   change: (v)=> @arrows.volume = v
```
In the example above, `@arrows` is an **arrows instance**. `@line` will be referred to as the **arrows container**, and it will be used as the parent scope of the arrows instance.

### markerBox
If there is a markerBox anywhere inside the arrows container, this indicates that you are using invisible lines. When you call setup, the system will remove all the children of the arrows container. One gotcha: make sure you use the arrows container when you call `FlowArrows`, otherwise you might find that portions of your schematic suddenly disappear — if you're using a markerBox, then the arrows container should contain only invisible lines and the markerBox.

<br>
## Instance Hierarchy
An arrows instance contains several layers. In order from outer to inner:

1. the **arrows instance** (also known as a "Set" in advanced usage), encompassing...
2. one or more **segments**, encompassing...
3. individual **arrow** objects.

Both the arrows instance and the segments support all the [instance properties](#instance-properties) listed below. That is, you can adjust the flow for an entire arrows instance (and everything it contains), or just for one segment within it. To figure out the name of a segment, mouse over an arrow and look in the browser console.

<br>
## Instance Properties

<br>
### flow
```coffee
@arrows.flow = 1
```
Adjusts the speed of arrows movement. The typical range is -1 to 1, but you can use any number. Please only use this property to convey the speed of fluid flow. Do not use this just for visual effect/emphasis — it must *mean* "rate of flow".

<br>
### pressure
```coffee
@arrows.pressure = Pressure.drain
```
Adjusts the pressure color of the arrows. Compatible with other pressure features used throughout SVGA, including values from the [[Pressure]] tool and scope [[@pressure]] values.

<br>
### visible
```coffee
@arrows.visible = false
```
Sets whether this arrows instance (or segment) is visible. Only boolean values are allowed (which is why this property isn't named "alpha"). If an arrows instance is invisible, all the segments within it are invisible regardless of their visibility value.

<br>
### volume
```coffee
@arrows.volume = 1
```
Adjusts the size of the arrows, representing the volume of flow.

<br>
### Deprecated
There's also an `@arrows.scale` property, but it's deprecated in favour of `@arrows.volume`.

<br>
## System Properties
The FlowArrows system offers a number of configuration options. These options apply to any `FlowArrows` calls that come afterward, so you can use different values for different sets of arrows.

That said, it's *highly* recommend that you stick to the default values. Some of these options are pretty ill-considered, and when FlowArrows was first ported from Flash it... wasn't done with a great deal of care. So the way that they work now might change (or *disappear*) in a future version. Better to ween yourself off these customizations while you can.

<br>
### CONNECTED_DISTANCE
```coffee
FlowArrows.CONNECTED_DISTANCE = 1
```
How close must two physically-disconnected points be to be treated as part of the same line?

<br>
### FADE_LENGTH
```coffee
FlowArrows.FADE_LENGTH = 50
```
Over how great a distance do Arrows fade in/out?

<br>
### MIN_EDGE_LENGTH
```coffee
FlowArrows.MIN_EDGE_LENGTH = 8
```
How long must an edge be to survive being culled?

<br>
### MIN_SEGMENT_LENGTH
```coffee
FlowArrows.MIN_SEGMENT_LENGTH = 200
```
How long must a segment be before we put arrows on it?

<br>
### SCALE
```coffee
FlowArrows.SCALE = 0.5 # Note: The default is now 0.5, not 1
```
Visible size of arrows is multiplied by this value. It's not factored in to any of the other size/distance/speed values.

<br>
### SPACING
```coffee
FlowArrows.SPACING = 600
```
APPROXIMATELY how far apart should arrows be spaced? (+/-)50%

<br>
### SPEED
```coffee
FlowArrows.SPEED = 200
```
The speed Arrows move per second when flow is 1.
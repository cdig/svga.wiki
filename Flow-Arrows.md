> ### Power -------••• Ease
>```coffee
>Take "FlowArrows", (FlowArrows)->
>```

The FlowArrows tool works very much like it did before. You bake your lines in Flash, and paste the result into your Symbol code. In v3, the setup code has been simplified a fair bit, so make sure you're using the new v3 BakeLines tool. Existing animations' baked lines data will be automatically revised during the [v2-to-v3 upgrade](v2-to-v3-Upgrade-Guide).

Here's an example of creating and using flow arrows.
```coffee
@arrows = FlowArrows @line, {x:0,y:0},{x:0,y:100},{x:50,y:0},{x:50,y:100}

Control.button
  name: "FULL POWER"
  click: ()=> @arrows.pressure = Pressure.max

Control.slider
  name: "Speed"
  change: (v)=> @arrows.flow = v
```
In the example above, `@arrows` is known as an **arrows instance**.

<br>
## Instance Hierarchy
An arrows instance contains several layers. In order from outer to inner:

1. the **arrows instance** (also known as a "Set" in advanced usage), encompassing...
2. one or more **segments**, encompassing...
3. individual **arrow** objects.

Both the arrows instance and the segments support all the [instance properties](#instance-properties) listed below. That is, you can adjust the flow for an entire arrows instance (and everything it contains), or just for one segment within it. To figure out the name of a segment, mouse over a flow arrow and look in the browser console to see the name.

<br>
## Instance Properties

### flow
```coffee
@arrows.flow = 1
```
Adjusts the speed of arrows movement. The typical range is -1 to 1, but you can use any number. Please only use this property to convey the rate of fluid flow. Do not use this just for visual effect/emphasis — it must *mean* "rate of flow".

### pressure
```coffee
@arrows.pressure = Pressure.drain
```
Adjusts the pressure color of the arrows. Compatible with other pressure features used throughout SVGA, including values from the [[Pressure]] tool and scope [[@pressure]] values.

### scale
```coffee
@arrows.scale = 1
```
Adjust the visual scale of the arrows. The actual scale value used to size the individual arrow objects is computed as follows:
```coffee
FlowArrows.SCALE * arrowsInstance.scale * segment.scale * fade
```
Where `fade` is the scale factor applied when the arrow is at the beginning and end of its path.

Please avoid using the scale property except where absolutely necessary for visual clarity (eg: in a GA where the arrows move through a small space). Using this property for visual effect/emphasis (for instance, making fast arrows big and slow arrows small) suggests a meaning where none exists, which lessens the educational clarity of the animation. This property may be removed in an upcoming version of SVGA.

### visible
```coffee
@arrows.visible = false
```
Sets whether this arrows instance (or segment) is visible. Only boolean values are allowed (which is why this property isn't named "alpha"). If an arrows instance is invisible, all the segments within it are invisible regardless of their visibility value.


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
FlowArrows.SCALE = 1
```
Visible size of arrows is multiplied by this value — it's not factored in to any of the other size/distance/speed values.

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
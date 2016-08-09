Making your own controls is a very advanced topic, and should not be undertaken without allocating quite a bit of time for design and cross-device testing. It's also expected that you be very familiar with the workings of the SVG DOM, and all the other tools outlined under the Advanced section of the SVGA docs. Most controls will need to use the [[SVG]] tool, [[TRS]] or [[Scope]], [[Input]] and [[KeyMe]], [[Tween]], and more.

Common gotchas and helpful tips will be collected here.

<br>

### TypeError: Control.foo is not a function
If you get `TypeError: Control.foo is not a function`, that means the Control didn't instantiate fast enough. Counterintuitively, Controls don't use The Registry because they're not instantiated with a string name (which is required for the Registry) — they're instantiated by property access on the Control object. So you need to watch out for slow inits, and revise accordingly.
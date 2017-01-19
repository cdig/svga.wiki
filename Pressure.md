> ### Power ---------• Ease
>```coffee
>Take "Pressure", (Pressure)->
>```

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

Pressure is actually a standalone project, maintained separately from SVGA. For more, see: https://github.com/cdig/pressure
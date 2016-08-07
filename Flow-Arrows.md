> ### Power -------••• Ease
>```coffee
>Take "FlowArrows", (FlowArrows)->
>```

The FlowArrows system works just like it did before. You bake your lines in Flash, and paste the result into your Symbol code. In v3, the setup code has been simplified a fair bit, so make sure you're using the new v3 BakeLines tool. (Existing animation's baked lines data will be automatically revised during the [v2-to-v3 upgrade](v2-to-v3-Upgrade-Guide).)

## System Properties
The FlowArrows system offers a number of configuration options. These options apply to any `FlowArrows` calls that come afterward, so you can use different values for different sets of arrows.

```coffee
FlowArrows.SCALE: 1 # Visible size of arrows is multiplied by this value — it's not factored in to any of the other size/distance/speed values
FlowArrows.SPACING: 600 # APPROXIMATELY how far apart should arrows be spaced? (+/-)50%
FlowArrows.FADE_LENGTH: 50 # Over how great a distance do Arrows fade in/out?
FlowArrows.MIN_SEGMENT_LENGTH: 200 # How long must a segment be before we put arrows on it?
FlowArrows.SPEED: 200 # The speed Arrows move per second when flow is 1
FlowArrows.MIN_EDGE_LENGTH: 8 # How long must an edge be to survive being culled?
FlowArrows.CONNECTED_DISTANCE: 1 # How close must two physically-disconnected points be to be treated as part of the same line?
```

## Instance Properties
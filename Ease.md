> ### Power ---------• Ease
>```coffee
>Take "Ease", (Ease)->
>```

A bunch of little easing functions.

They take in a number somewhere between A and B, and remap that number to the same distance between C and D.

```coffee
Take "Ease", (Ease)->
# Ease.linear(@input, inputMin, inputMax, outputMin, outputMax)
  Ease.linear(5, 0, 10, 0, 100) # The result will be 50
```

There's a bunch of other easing functions you can read about here: https://github.com/cdig/ease

There's one special easing function unique to SVGA, for easing from one value to another at a certain rate.

```coffee
Take "Ease", (Ease)->
# newCurrentValue = Ease.ramp(currentValue, targetValue, rateOfChange, dT)
  currentSpeed = Ease.ramp(@currentSpeed, targetSpeed, @deltaSpeed, dT)
```

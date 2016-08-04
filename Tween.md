> ### Power ------•••- Ease
>```coffee
>Take "Tween", (Tween)->
>```

Tween creates an animation from one value to another. You give it
* a starting value,
* an ending value,
* a duration in seconds,
* and a function to call every frame, known as the `tick` function.
```coffee
# Count from 0 to 1 over 5 seconds
Tween 0, 1, 5, (currentValue)-> console.log currentValue
```
You can also tween the properties of an object, by calling Tween with
* an object with initial values,
* an object with final values,
* a duration in seconds,
* and a tick function.
```coffee
# Animate myScope from its current x,y to 5,2 in 1 second
from = { x: @x, y: @y }
to = { x: 5, y: 2 }
tick = (currentObj)->
  @x = currentObj.x
  @y = currentObj.y
Tween from, to, 1, tick
```
If you'd like to directly apply the animation to an existing object, then you don't need to bother with the tick function. This is almost certainly the form you'll use most of the time, since it's so much more concise.
```coffee
# This is exactly the same as the previous example
Tween @, {x:5, y:2}, 1
```


## Options
Instead of a tick function, you can provide an options hash for greater customization.
```coffee
# Count from 0 to 4 in 8 seconds, with linear easing, starting 25% of the way through
Tween 0, 4, 8,
  ease: "linear"
  pos: 0.25
  tick: (v)-> console.log v
```
There are quite a few options available. Read on!


### Ease
`ease` lets you choose an ease curve to apply to the tweened values.
```coffee
Tween from, to, time, ease: "linear", ...
```

* "cubic" is the default, and is a simple cubic ease-in-out
* "linear" will leave the tween flat, and should probably not be used because it's ugly.

You can also use a function.
```coffee
stepCurve = (v)-> Math.round(v * 10)/10
Tween from, to, time, ease: stepCurve, ...
```
The ease function should take and return a single number. The input number will be the current value of `pos`, and the returned number should be the eased value of `pos`. The typical range of inputs and outputs is 0 to 1. The input might be less than 0, but it will never be greater than 1. You are free to return a value less than 0 or greater than 1. This is useful if, for instance, you want to do something springy.


### Mutate
When `mutate` is false (the default) the from/to objects are left untouched. A new object will be created to hold the tweened values, and that's what'll be passed to the `tick` function each frame.
```coffee
Tween fromObj, toObj, time,
  mutate: false # default
  tick: (o)-> console.log o is fromObj # false
```
But if you set the `mutate` option to true, then the tween will directly mutate the `from` object.
```coffee
Tween fromObj, toObj, time,
  mutate: true
  tick: (o)-> console.log o is fromObj # true
```
If you omit the `tick` function, `mutate` will now default to true. This was designed to be the nicest syntax for Tween, since it's probably going to be the most popular usage.
```coffee
Tween fromObj, toObj, time # No tick function — will mutate fromObj
```


### Pos
`pos` lets you set an initial percentage of completion. The default range is 0 to 1. Negative values are allowed. Values greater than 1 will be clamped.

Internally, the tween increments `pos` every frame, and will stop tweening when `pos` reaches a value >= 1. The `duration` you provide is the amount of time it will take the `pos` to travel from 0 to 1, so if you start at 0.5 then the actual duration will be halved, and if you start at -1 then the actual duration will be doubled.


### Then
`then` is a function to run when the animation completes.
```coffee
Tween from, to, time, then: ()-> console.log "DONE"
```
This is a great way to chain tweens to run one after another.
```coffee
Tween from1, to1, time1, then: ()-> Tween from2, to2, time2, then: ()-> console.log "DONE BOTH"
```
If that inlining is a little too crazy for you, here's another way to write that.
```coffee
Tween from1, to1, time1, then: ()->
  Tween from2, to2, time2, then: ()->
    console.log "DONE BOTH"
```
*(Hmm. Maybe I should make Tween return a promise?)*


### Tick
`tick` is the function to run each frame, called with the current value of the tween. If you're tweening a number, then `tick` will be called with a number. If you're tweening an object, then tick will be called with an object.


## Advanced


### Interruption
If you start a non-mutating tween, then start another non-mutating tween with the same tick function, it'll "interrupt" the old tween.
```coffee
tick = (v)-> console.log v
# Count from 0 to 1 over 5 seconds
Tween 0, 1, 5, tick
# Belay that order! Count from 0 to 1 over 2 seconds.
Tween 0, 1, 2, tick
```
If you start a mutating tween, then start another mutating tween with the same fromObject, it'll "interrupt" the old tween.
```coffee
tick = (v)-> console.log v
# Move from 0 to 1 over 5 seconds
Tween @, {x:1}, 5, tick
# Belay that order! Move from 0 to 1 over 2 seconds.
Tween @, {x:1}, 2, tick
```


### Tween.cancel
If you'd like to cancel a tween, capture the return value when you start the tween, then pass it to `Tween.cancel` when you want to stop it.
```coffee
tween = Tween 0, 1, 1, tick
Tween.cancel tween


### The `tween` State Object
As you saw above, the call to `Tween` returns an object. The `tick` callback and the `then` callback also get this object as a second argument.
```coffee
tween = Tween {x:0,y:0}, {x:5,y:2}, 1, (o,t)-> console.log t.to is tween.to # true
```
If you change this object, stuff will probably go all wonky. You have been warned.
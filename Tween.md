> ### Power ------•••- Ease
>```coffee
>Take "Tween", (Tween)->
>```

Tween creates an animation from one value to another. You give it
* a starting value,
* an ending value,
* a duration in seconds,
* and a function to call every frame with the next value.

```coffee
# Count from 0 to 1 over 5 seconds
Tween 0, 1, 5, (v)-> console.log v
```
You can also tween the properties of an object, by calling Tween with
* an object with initial values,
* an object with final values for all the properties you want to animate,
* a duration in seconds,
* and a function to call every frame. The function will be given an object with the current value for each property.
```coffee
Tween myScope, {x:5, y:2}, 1, (o)-> myScope.x = o.x; myScope.y = o.y
```

### Chaining
Tween calls can be chained together, to create animations that run one after another.
```coffee
tick = (v)-> console.log v
# Count from 0 to 1 over 5 seconds, then count from 1 to 0 over half a second
Tween 0, 1, 5, tick, Tween 1, 0, 0.5, tick
```
If you provide a function instead of another tween, we'll call that function when the tween ends.
```coffee
tick = (v)-> console.log v
# Count from 0 to 1 over 5 seconds, then count from 1 to 0 over half a second, then log "DONE 0"
Tween 0, 1, 5, tick, Tween 1, 0, 0.5, tick, (v)-> console.log "DONE #{v}"
```

### Interruption
If you start a tween, then start another tween with the same tick function, it'll "interrupt" the old tween.
```coffee
tick = (v)-> console.log v
# Count from 0 to 1 over 5 seconds
Tween 0, 1, 5, tick
# Belay that order! Count from 0 to 1 over 2 seconds.
Tween 0, 1, 2, tick
```

### Options
Instead of a callback, you can provide an options hash for greater customization.
```coffee
Tween 0, 1, 2,
  ease: "linear"
  mutate: true
  next: ...
  pos: 0.5
  tick: (v)-> console.log v
```

Basic:
* `ease` lets you choose a different ease curve. There are 2 built-in options: `"cubic"` and `"linear"`.
* `mutate`, if set to true, will mutate the `from` object.
* `next` is how you do chaining when using an options hash. Just put the next tween here, and we'll run it when this tween finishes.
* `pos` lets you set an initial percentage of completion. The default is 0. Negative values are allowed.

Advanced:
* `ease`: You can also provide a function, which should take and return a single number. The input number will be the current value of `pos`, and the output value should be the eased value of `pos`. Both input and output are normalized to the range 0-1, but you are free to return a value less than 0 or greater than 1. This is useful if, for instance, you want to use spring easing.
* `mutate`: By default, the from/to objects are left untouched. A new object will be created to hold the tweened values, and that's what'll be passed to the `tick` function each frame. But if you set the `mutate` option to true, then the tween will directly mutate the `from` object. In this case, the `tick` function can be omitted.
* `next`: Technically, you can provide it as a property of the options hash OR as a 5th argument. Whatever is easier. If you provide both, the options hash will win.
* `pos`: Internally, the tween increments `pos` every frame, and will stop tweening when `pos` reaches a value >= 1. The `duration` you provide is the amount of time it will take the `pos` to travel from 0 to 1, so if you start at 0.5 then the actual duration will be halved, and if you start at -1 then the actual duration will be doubled.

### Anima
Tween can be used to create a special closure that stores an animated value. This makes it easier to create smooth transitions, without needing to create a bunch of variables. Once you've made an anima, you can call it with a value and a duration to run a tween starting from the current value, ending at the new value. The anima closure has exactly the same features and signature as Tween, but without the `from` and `tick` arguments, since those values are stored internally.
```coffee
xAni = Tween.anima 0, (v)-> scope.x = v
# Animates from 0 to 2 over 1 second
xAni 2, 1

# Interrupts the above animation with a new chained animation
xAni -2, 1, xA 0, 1

# Supports objects, options, etc
oAni = Tween.anima {x:0}, (v)-> console.log v.x
oAni {x:5}, 3, ease:"linear", next: ()-> console.log "DONE"

# Supports mutation — this is so fancy!
myObj = {v:0}
myAni = Tween.anima myObj, mutate: true
myAni {v:10}, 2
```

### Tween.cancel
If you'd like to cancel a tween, capture the return value when you start the tween, then pass it to `Tween.cancel` when you want to stop it.
```coffee
tween = Tween 0, 1, 1, tick
Tween.cancel tween

anima = Tween.anima 0, tick
animaTween = ani 2
Tween.cancel animaTween
```

### Secrets
The tick callback, and the done callback, can take a second argument: the tween state object. If you change it, stuff will probably go all wonky. You have been warned.
```coffee
Tween {x:0,y:0}, {x:5,y:2}, 1, (o,t)-> console.log t.to, t.from
```
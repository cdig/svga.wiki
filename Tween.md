# Tween
> ### Power ———•— Ease
>```coffee
>Take "Tween", (Tween)->
>```

Tween animates a number from one value to another. You give it a starting and ending value, a duration in seconds, and a function to call every frame with the current value.

```coffee
# Count from 0 to 1 over 5 seconds
Tween 0, 1, 5, (v)-> console.log v
```

### Chaining
Tween calls can be chained together, to create animations that run one after another.
```coffee
tick = (v)-> console.log v
# Count from 0 to 1 over 5 seconds, then count from 1 to 0 over half a second
Tween 0, 1, 5, tick, Tween 1, 0, 0.5, tick
```

### Anima
Tween can be used to create a special closure that stores an animated value. This makes it easier to create smooth transitions, without needing to create a bunch of variables. Once you've made an anima, you can call it with a value and a duration to run a tween starting from the current value, ending at the new value. The anima has exactly the same features and signature as Tween, but without the `from` and `tick` arguments, since those values are stored internally.

```coffee
xA = Tween.anima 0, (v)-> scope.x = v
# Animates from 0 to 2 over 1 second
xA 2, 1

# Interrupts the previous animation with a new chained animation
xA -2, 1, xA 0, 1
```

### Tween.state(current, tick)
Returns a closure that holds the current tweened value. This is very useful for creating animated properties, since you don't have to manage the state yourself.
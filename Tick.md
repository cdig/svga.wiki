> ### Power ------••-- Ease
>```coffee
>Take "Tick", (Tick)->
>```

The Tick tool registers a function to be executed every frame in an [[RAF]] loop. It's the easiest way to implement imperative every-frame animation outside of a [Scope](Scopes#tick) (which offers an `@tick` hook function with slightly more behaviour than this Tick tool).

The function given to Tick should take two arguments.
```coffee
Tick (time, dt)-> console.log "I'm ticked off!"
```
Both `time` and `dt` are measured in seconds. `time` starts at 0 when the browser window is opened.

### Imperative vs Declarative
If you know what those words mean, then it's probably enough for you to know this:
* Tick is imperative
* [[Tween]] is declarative

If you don't know what this means, take a look at [[Types of Animation]].

### dt Upper Limit
If the frame rate drops below 2 FPS, `dt` will be capped at 0.5 seconds, so the rate of motion will start to degrade. `time` will advance in 0.5 second intervals to preserve sanity, which means the simulation time will drift relative to wall time. We go all the way down to 2 FPS so that developers can clearly see if their FPS drops below the minimum allowable FPS of 5.
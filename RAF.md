> ### Power ----•••--- Ease
>```coffee
>Take "RAF", (RAF)->
>```

The RAF tool is a wrapper around requestAnimationFrame. Just like requestAnimationFrame, you give it a function, and it will run that function the next time the browser is ready to redraw. Your function is only called once.

In addition to the standard requestAnimationFrame behaviour, RAF will throw an error if you try to make it run the same more than once per tick. If you'd like to avoid this error, you can use the following form.

```coffee
myFn = ()-> console.log "This will only happen once. Guaranteed."
RAF myFn, true
RAF myFn, true
```

By passing `true` as the second argument, you are asking RAF to just ignore duplicate back-to-back calls with the same function. This is useful if you don't know whether the same function might be given to RAF in two different places in the system, or if a higher-frequency event (like mousemove) might try to add a callback to RAF multiple times before RAF has a chance to run.

RAF isn't particularly useful outside of low-level system code, so you'll probably want to take a look at [[Tick]] instead.

### Low-level details for nerds
https://medium.com/@paul_irish/requestanimationframe-scheduling-for-nerds-9c57f7438ef4#.58jg7eqr5
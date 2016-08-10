> ### Power ----•••--- Ease
>```coffee
>Take "RAF", (RAF)->
>```

The RAF tool is a wrapper around requestAnimationFrame. Just like requestAnimationFrame, you give it a function, and it will run that function the next time the browser is ready to redraw. Your function is only called once.

In addition to the standard requestAnimationFrame behaviour, RAF will throw an error if you try to make it run the same function twice in one tick. If you'd like to avoid this error, you can use the following form.

```coffee
myFn = ()-> console.log "This will only happen once. Guaranteed."
RAF myFn, true
RAF myFn, true
```

By passing `true` as the second argument, you are asking RAF to just ignore duplicate calls with the same function.

RAF isn't particularly useful outside of low-level system code, so you'll probably want to take a look at [[Tick]] instead.
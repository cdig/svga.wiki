> ### Power ------••-- Ease
>```coffee
>Take "Resize", (Resize)->
>```

The Resize tool registers a function to be called every time the browser viewport changes size.

```coffee
Resize ()-> console.log "Growth spurt, anyone?"
```

Note that the Resize tool will also immediately run the function you pass it, since this is the most commonly desired behaviour.

Resize doesn't give your function any arguments.
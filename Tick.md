> ### Power ------••-- Ease
>```coffee
>Take "Tick", (Tick)->
>```

If the frame rate drops below 10FPS, `dt` will be capped at 0.1 seconds, so the rate of motion will start to degrade. `time` will advance in 0.1 second intervals to preserve sanity, so the simulation time will drift relative to wall time.
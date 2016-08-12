> ### Power ---------• Ease
>```coffee
>Take "Highlight", (Highlight)->
>```

The Highlight tool creates a group of elements that light up when you tap or hover any one of them.

```coffee
Highlight @child1, @child2
```

You can use it to light up a Control instance, too.

```coffee
button = Control.button name: "Button" ...
Highlight button, @child1, @child2
```

The highlight effect is shown for a few seconds, then turns itself off. The effect is animated so long as the device is able to maintain 30FPS. If the device is too slow, the animation is disabled to improve performance.

### How It Works
The Highlight attaches a few [[Input]] handlers to the elements (or scopes) you provide, and scans for any nested `<path>`s or `<rect>`s. The nested paths or rects will be given an animated gradient stroke on hover, and then restored to their original stroke after.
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

### How It Works
If a given element (or any descendant) has a stroke or fill, then when the highlight becomes active we'll replace that stroke or fill with an animated gradient. We restore the original stroke or fill after 4 seconds. One of three gradients will be used — light, dark, or medium — depending on whether the stroke/fill is pure white, pure black, or otherwise. The highlight effect will be activated if the element is hovered over with a mouse, or tapped with a finger. For performance reasons, we won't activate the hover effect if the user sliders their finger over a highlight symbol — it must be a direct tap. Only one set of elements will be highlighted at a time. The effect is animated so long as the device is able to maintain 20FPS. If the device is too slow, the animation is disabled to improve performance.
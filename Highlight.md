> ### Power ---------• Ease
>```coffee
>Take "Highlight", (Highlight)->
>```

The Highlight tool makes a set of elements light up when you tap or hover any one of them.

```coffee
Highlight @child1, @child2
```

You can use it to light up a Control instance, too.

```coffee
button = Control.button name: "Button" ...
Highlight button, @child1, @child2
```

### How It Works
If a given element (or any descendant) has a stroke or fill, then when the highlight becomes active that stroke or fill will be replaced with an animated gradient. The original stroke or fill is restored after 4 seconds. To preserve detail, one of three gradients will be used — light, dark, or medium — depending on whether the stroke/fill is pure white, pure black, or otherwise. The highlight effect will be activated if the element is hovered over with a mouse, or tapped with a finger. For performance reasons, we won't activate the hover effect if the user sliders their finger over a highlight symbol — it must be a direct tap. Only one group of elements will be highlighted at a time. The effect is animated so long as the device is able to maintain 20FPS. If the device is too slow, the animation is disabled to improve performance.

## Rules
Please keep in mind the [restrictions on touch input](Input#restrictions-on-touch-input).

#### Exceptions
So long as each highlight group has at least one element that is obviously touchable and large enough to touch, then the entire group gets a pass. It's only when the entire group is untouchably small, or does not have an obviously touchable element, that the group is violating the restrictions.
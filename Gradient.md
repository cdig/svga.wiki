> ### Power ------••-- Ease
>```coffee
>Take "Gradient", (Gradient)->
>```


** THIS IS A STUB **

You have to use #RRGGBB hex colors. CSS3 colors don't work.

The stop values you provide can take 2 forms.
* A CSS2 color string, like `"#F00" or `"white"`
* An object with properties for `color` and optionally `offset` and `opacity`


### gradientUnits
By default, the gradient is stretched over the surface of the element. If the element has no width or no height (ie: if it's a perfectly horizontal or vertical path), then the gradient won't be rendered (to avoid a divide by 0 error). To work around this, you need to set the `gradientUnits` property to `"userSpaceOnUse".
```coffee
props =
  x1:-10
  y1:-10
  x2: 10
  y2: 10
  gradientUnits: "userSpaceOnUse"
Gradient.linear name, props, "#F00", "#0F0", "#00F"
```
With the `gradientUnits` set thusly, the x and y props specify actual positions within the coordinate space of the element the gradient is applied to. No gradient stretching-to-fit occurs.

See here: https://www.w3.org/TR/SVG/coords.html#ObjectBoundingBox
And here: https://www.w3.org/TR/SVG/pservers.html#LinearGradientElementGradientUnitsAttribute
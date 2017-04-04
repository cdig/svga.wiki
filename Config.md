The config file lets you customize some aspects of your SVGA, allowing you to selectively enable or disable features. Below, we'll look at each of the options in this file, what it does, and what you can do with it.

<br>

## Background
```coffee
background: true
```
With the default `true` setting, the animation will have a grey background, and a control for adjusting the background color will be added to the GUI. 
<br><br>

```coffee
background: false
```
By setting the background to `false`, the animation will have a static white background, suitable for embedding in a cd-module.
<br><br>

```coffee
background: "#0063be"
```
You can also use a string value to set the background to a specific color.


<br>

## ControlPanel
```coffee
Config:
  controlPanel:
    vertical: true
    x: 0
    y: 0
```
The `controlPanel` property isn't included by default, so if you want to customize the panel you need to add this property. Then, inside the `controlPanel` property, you can add any of the three sub-properties `vertical`, `x`, and/or `y`.

The `vertical` property lets you control which layout mode to use. The `vertical: true` mode stacks the rows of controls one on top of the other, which is normally used when the viewport is wide. The `vertical: false` mode stacks the rows of controls in short groups, then places them side-by-side, which is the mode normally used when the viewport is narrow. If you do not specify a value for `vertical`, the layout will be dynamically determined based on the shape of the viewport.

The `x` and `y` properties, if specified, will set the position of the control panel. The values range from -1 to 1. -1 for x and y will put the panel in the top left, while 1 for x and y will put the panel in the bottom right. You can use decimal values to pull the panel a bit away from the edges/corners, if you'd like. Any exposed corners of the panel will be rounded. If you only specify one of `x` or `y`, the other will default to 0 (center). If you specify neither, the panel will position itself based on the panel layout mode — center right when using the vertical layout, and bottom center when using the horizontal layout.

<br>

## Nav
```coffee
nav: true
```
With Nav enabled, the animation will move and scale your graphic to fit within the view, and then add GUI controls for navigation. Usage note: You should **not** enable Nav for an SVGA in a cd-module. Otherwise, users on a touch device might get stuck and not be able to scroll past it. There'll be a workaround for this in the future.
<br><br>

```coffee
nav: false
```
With Nav disabled, the animation use the bounds established by your stage size in Flash, zoomed to fit as large as possible in the viewport. If there is extra height available, the upper and lower edges will be expanded. If there is extra width available, the left and right edges will be expanded. No cropping or aspect-distortion will occur.

<br>

## Custom Options
```coffee
quality: "superb"
```
You can add your own custom variables to the config file. To access them in your animation, you'll need to add `Mode` to your Takes. Then, in your code, you can say:

```coffee
customQuality = Mode.get "quality"
console.log customQuality # "superb"
```

You can use this to pass in any primitive value (string, number, boolean), or a nested object containing primitives. Arrays aren't supported yet, but if you need them just ask.

You can also pass these values in via the HTML where your SVGA is loaded. For instructions on that, [see here](https://github.com/cdig/lunchboxsessions/wiki/Module-Embedded-Content). If you pass in a numeric value via HTML, you might need to convert it from a string to a number. Here's the recommended way to do that (note the `+` operator in the coffeescript code):

```html
<object data="animations/my-svga.min.html" x-power-level="9001"></object>
```

```coffee
powerLevel = +Mode.get "power-level"
```

In HTML, the naming convention for custom attributes is `x-lowercase-with-dashes`. You must have the `x-` prefix in your HTML, and you must _not_ have it in your coffee code when calling `Mode.get`.

`Mode.get` will load from the HTML first, and then fall back to the config.coffee file second. If neither match, the value will be `undefined`.
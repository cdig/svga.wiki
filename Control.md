> ### Power ------•••• Ease
>```coffee
>Take "Control", (Control)->
>```
> ### THIS IS A STUB

<br>
## Button
```coffee
Control.button
  name: "The Label"
  click: ()=> ...
```
A button that runs a function when clicked/tapped. You must use a `()=>` bound function for the click handler, or `@`-style scope references won't work.

<br>
## Divider
```coffee
Control.divider()
```
A visual divider between sections of the control panel. No behaviour.

<br>
## Slider
```coffee
Control.button
  name: "The Label"
  change: (v)=> ...
```
A slider that runs a function when moved. The function is given the current position of the slider, in the range 0 to 1. You must use a `()=>` bound function for the change handler, or `@`-style scope references won't work.
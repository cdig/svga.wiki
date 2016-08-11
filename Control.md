> ### Power -------••• Ease
>```coffee
>Take "Control", (Control)->
>```

Control is the tool you use to add GUI controls to your animation. Each control you create is added in order to the Control Panel. The Control Panel layout is dynamic, and adapts based on the size and shape of the viewport.

Below, you'll find a list of the current controls and how to use them. More options are [coming soon](Feature-Status#-will-be-in-v3-eventually-pending-feedback-and-rd). By all means, request new controls. Creating [new kinds of controls](Making-Controls) is an advanced topic, so you'll need involve Ivan in the process.

These controls are the *only* permitted form of interaction with an animation. This restriction is motivated by the fact that dealing with touch input is colossally more difficult than dealing with mouse input (for the time being, until the web standards catch up to Microsoft and Apple).

### A Note About Bound Functions
In the examples below, you'll see `()=>`, which is a special form of function in CoffeeScript known as a "bound function". You need to use bound functions with controls, or else `@` will not work correctly inside the function.

<br>
# Types of Control

<br>
### Button
```coffee
Control.button
  name: "The Label"
  click: ()=> ...
```
A button that runs a function when clicked/tapped. The width of the button is based on the length of the name.

<br>
### Divider
```coffee
Control.divider()
```
A visual divider between sections of the control panel. No behaviour.

<br>
### Slider
```coffee
Control.slider
  name: "The Label"
  change: (v)=> ...
```
A slider that runs a function when moved. The function is given the current position of the slider, in the range 0 to 1. The width of the slider thumb is based on the length of the name. The track width expands to fill the width of the Control Panel.

If you'd like to start the slider at a specific position, use the `value` property.
```coffee
Control.slider
  name: "The Label"
  value: 0.5
  change: (v)=> ...
```

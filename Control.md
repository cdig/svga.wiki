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

# Setting Up A Control
If you want to use a Control, your Take statement must, at minimum, take Symbol and Control.
`Take ["Symbol", "Control"], (Symbol, Control)->`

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

If you are using the button to toggle a boolean (@something = !@something), you have to set a timeout for iOS, as click fires 2 events immediately undoing the change of state:
```coffee
blocked = false
Control.button
  name: "Name"
  click: ()=>
    return if blocked
    blocked = true
    setTimeout (()-> blocked = false), 100
    # YOUR CODE....
```

<br>

### Divider
```coffee
Control.divider()
```
A visual divider between sections of the control panel. No behaviour.

<br>

### Push Button
```coffee
Control.pushButton
  name: "The Label"
  on: ()=> ...
  off: ()=> ...
```
A button that runs a function when pressed down, and then another function when released.

<br>

### Selector
A segmented button-like element that can be placed in one of several modes. Kinda like a radio input.

First, you create the selector element.
```coffee
solSelector = Control.selector
  name: "Active Solenoid"
```
The name is an optional label that will be placed above the button. Just omit that property if you don't want it:
```coffee
blankSelector = Control.selector()
```
Next, you add any number of modes that the selector can be in. It's recommended that you have three or four modes total. For two modes, you should use a toggle button (coming soon). More than four modes, you'll run out of space — talk to Ivan to figure out what to do in this case.

In this example, we add three modes.

```coffee
leftSol = solSelector.button
  name: "Left"
  click: ()=> @pilotSection.shift "right"

noSol = solSelector.button
  name: "None"
  click: ()=> @pilotSection.shift "center"
  active: true

rightSol = solSelector.button
  name: "Right"
  click: ()=> @pilotSection.shift "left"
```
We've created a variable to hold each of the three mode buttons so that they can be accessed later on (eg: if you want to add them to Highlight). This is not required. Also notice that the "None" mode is marked as active by default. It's a good idea to mark one of your modes as active.

The selector control is still rough. It might not work as intended. As always, just file bugs in the SVGA repo [issue tracker](https://github.com/cdig/svga/issues).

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
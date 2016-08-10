<br>
# Basic Explanation
A **Symbol** is the code that describes how one kind of element in your scene should behave. They're meant to be reusable, applying to many graphics within a single SVGA and easily copied from one SVGA to another.

<br>
# Creating A Symbol
Create a new coffee file in your project folder. Add the following template:
```coffee
Take ["Symbol"], (Symbol)->
  Symbol "SYMBOL_NAME", [], (element)->
    return scope =
      setup: ()->
```

### Symbol Name
Replace the `"SYMBOL_NAME"` string with the name of your symbol. It should be consistent with your coffee file name.

* coffee file: `my-symbol.coffee`
* symbol name: `"MySymbol"`

### Instance Names
After the Symbol name, you'll see an empty array.
```coffee
Symbol "SYMBOL_NAME", [], (element)->
```
Here's where you put your instance names. These are the IDs of elements in the SVG that should be instances of this symbol. Typically, they'll be the same as the instance names you added in Flash. Here's an example of a Cylinder symbol with two instances:

```coffee
Symbol "Cylinder", ["leftCylinder", "rightCylinder"], (element)->
```

If you have more than one graphic element with the same instance name in Flash, they'll all be matched to this Symbol. If any of them are siblings, they'll be given slightly tweaked scope IDs so that they each have a unique ID. See the [Scopes](Scopes#id) docs for more.


<br>
# Built-in Symbols
SVGA includes a few built-in symbols. These will be automatically paired up with elements in your SVG.

<br>
### HydraulicLine
This Symbol will automatically match any element with `"Line"` in the instance name.

HydraulicLine instances start out with a default pressure of 0, and automatically turn black in schematic mode by setting `@pressure = Pressure.black`. It's up to you to set them back to the desired color once the SVGA returns to animate mode.

Warning: Setting @stroke or @fill on a HydraulicLine will break @pressure. This is because @pressure has to do some fancy crap to make both connection nodes (which are fills) and the lines themselves (which are strokes) work properly.

<br>
### HydraulicField
This Symbol will automatically match any element with `"Field"` in the instance name.

HydraulicField instances start out with a default pressure of 0, and automatically turn white in schematic mode by setting `@pressure = Pressure.white`. It's up to you to set them back to the desired color once the SVGA returns to animate mode.


<br>
### Labels
This Symbol will automatically match the element with the `"labelsContainer"` instance name, if it exists.

It adds [Reactions](Action-Reaction) that show and hide the element when labels are toggled on and off. It will also dynamically change the text color of labels based on the background color, to preserve contrast.
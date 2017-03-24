The goals of the v3 upgrade:

1. Improve touchscreen usability
3. Improve content creation experience
2. Improve performance and technical foundations
4. Lay the foundation for bigger improvements in the future


<br>

# Pack Your Bags
### Upgrade Node
First, make sure you're running the [current version of Node](https://github.com/cdig/lunchboxsessions/wiki/Upgrading-Node). You only need to do this once.

### A Fresh Copy of Your Project
Make a copy of the project you'd like to upgrade. As usual, you only need the `source` and `resource` folders. Everything else will be generated automatically. Open Terminal and `cd` into your freshly copied project folder (which should NOT be in Dropbox). You can verify you're in the correct folder by running the `pwd` command.

### Verify That v2 Works
Next, we'll run The v2 Daily Command. Triple-click to select the entire line, copy, and paste into Terminal.

    clear && pwd && rm -rf bower_components node_modules npm-shrinkwrap.json system && for FILE in .gitignore bower.json gulpfile.coffee package.json; do curl -fsSO "https://raw.githubusercontent.com/cdig/svga-starter/v2/dist/$FILE"; done && mkdir system && mkdir system/fonts && cd system && for FILE in activity-begin.coffee activity-start.coffee bottom.kit top.kit _styles.scss _activity.scss; do curl -fsSO "https://raw.githubusercontent.com/cdig/svga-starter/v2/dist/system/$FILE"; done && curl -fsS https://raw.githubusercontent.com/cdig/svg-activity-starter/v2/dist/system/fonts/lato.scss > fonts/lato.scss && cd .. && npm install && bower update && gulp

* Errors? Bugs? Talk to Ivan, and he'll help you decide whether to fix them first, or just go ahead with the upgrade.
* Things look good? Proceed!


<br>

# Preflight Checks
A good place to start the manual portion of the upgrade process is in the FLA. Here is a list of things you'll need to delete, redraw, or tweak.

### User Interface
The GUI is now completely dynamic. The controlPanel, floating panels, and navOverlay will need to be deleted from your FLA. SVGA will give you an warning if it detects these symbols.

### Standard Symbols
If this animation is going to live on LBS, you should remove the Colors Legend and CDIG Live Schematic branding.

### Masks
Masks are complex and slow, so this feature has been removed. You'll need to find other ways to achieve the same visual effect. You'll see a message in the console if you have any masks in your SVG. Just delete them from your FLA. Tip: Open the Library in Flash, and delete anything with "Mask" in the name.

### Pressure Lines
In v2, you needed to convert your lines to fills. In v3, we need those lines to be lines (since lines have much better performance). Sorry! Connection nodes can be left as a group with a fill, that's fine. The [HydraulicLine](Symbols#hydraulicline) Symbol will detect whether a child is using a stroke or a fill, adapt accordingly.

### Dashed Lines (Pilot, Manifold, etc)
When Flash exports dashed lines, it converts them to fills. 🙄. This causes all sorts of problems. The solution (for now) is to put your dashed lines into a group(s), change the dashed style to a solid line style, export, and then [apply the dash behaviour](Scopes#dash) inside your SVGA code. You'll need to target your dashed lines from code, which is why they go into groups, separate from any lines that should remain solid.

### Stage & mainStage
You don't need to worry about the size of the Stage. You don't need to worry about aligning mainStage or its contents. SVGA is a lot smarter about all that now. You don't even need a mainStage anymore. It's totally optional.


<br>

# Takeoff

### Breaking Changes
The upgrade process will rewrite all of your source files, and will delete some files entirely. Here are a few things to watch out for:

* The `source/standalone/` folder will be deleted. If you were using any of the standalone features (eg: layering a cd-map over your SVG), that won't work anymore. Instead, you should do *everything* inside your SVG graphic and Symbol code.
* If the `source/assets/` folder just contains your main SVG, you're good. If it contains other files, you should manually delete them before upgrading. Again, *everything* goes in your SVG graphic and Symbol code.
* All SCSS files will be deleted. If you have any SCSS code, it's probably just [copypasta](http://knowyourmeme.com/memes/copypasta) bugfixes that are no longer necessary (pointer cursor, fonts).
* The `index.kit` and `svg-activity.json` files will be deleted. In v3, the generated SVG file will be entirely self-contained, making it as easy to work with as a SWF. No more worrying about getting the `name` and `data` and `id` right across a bunch of files.
* The `materials.kit` file will be deleted. We're not going to include Bill Of Materials in our SVGAs for the time being. It'll come back in a simpler form in a future version.

If any of these are deal-breakers, talk to Ivan!

### Upgrade
Let's do this! Triple-click to select the entire line, copy, and paste into Terminal.

    clear && pwd && rm -rf bower_components node_modules node_modules.zip npm-shrinkwrap.json public system && rm -rf source/activity/activity.scss source/activity/materials.kit source/index.kit source/libs.js source/standalone source/svg-activity.json && mv source/**/* source/ && rm -rf source/activity source/assets && cp "`cat ~/.dropbox/info.json | ruby -e "require 'JSON'; puts JSON.parse(ARGF.read)['business']['path'] + '/System/node_modules/svga_v3.zip'"`" node_modules.zip && unzip -oqq node_modules.zip && rm -rf __MACOSX node_modules.zip && for FILE in .gitignore bower.json gulpfile.coffee package.json source/config.coffee; do curl -fsS https://raw.githubusercontent.com/cdig/svga-starter/v3/dist/$FILE -o $FILE; done && bower update && curl -fsSO https://raw.githubusercontent.com/cdig/svga/v3/v2-to-v3.coffee && gulp --gulpfile v2-to-v3.coffee && rm v2-to-v3.coffee && gulp

If the upgrade completes successfully, gulp will run, a browser window will open, and it'll almost certainly be blank or glitchy. Thus ends the automated portion of the upgrade process.


<br>

# Contents May Have Shifted
The first place to check is the browser console. You might see some warnings. You might see some errors. If you see an error message with some `^^^` upward pointing arrowheads, that means to look at the line directly above the error for additional context. For instance, if a particular element is related to an error, it'll be logged directly above the error message. This makes it a lot easier to explore the context of an error message, without dipping into advanced features like the debugger.

Now, let's look at what's changed in the code.

### Files You Can Delete
* If you have any files that create Symbols for controls, you can just delete those entirely. Controls are now dynamic.
* If your `root` symbol was just used to set up controls and manage state (eg: animate/schematic mode), you can probably delete that file entirely.

### #X
You'll see a lot of `#X` comments — those are places where the upgrade script has made changes. Note that it doesn't mark every spot that's changed (because some of them are.. tricky), but it marks as many places as it can.

### Take
The `Take` call at the top of your symbol code has been stripped down to a minimum.

### Defining Symbols
Symbols are now defined using the [Symbol](Symbols) function. Your code has been rewritten from the old `activity.mySymbol` and `activity.registerInstance("foo", "foo")` form to the new `Symbol "mySymbol", ["foo"]` form. See the [Symbol](Symbols) docs for more info.

In some v2 symbols, you'd see this...
```coffee
# In the root.coffee file
activity.registerInstance("root", "root")
activity.registerInstance("otherThing", "otherThing")
```
The automated upgrade script will have turned that into..
```coffee
Symbol "root", ["root", "otherThing"], (element)->
```
... which is wrong, because it'll try to make the "otherThing" element into a "root" instance. You should move the "otherThing" instance name over to the "otherThing" symbol file.

### Scope
Instead of `scope.thing` you now say `@thing`. Your code has been rewritten to use this new syntax.

A lot of the built-in properties and functions on the scope have changed. The automated upgrade should have replaced the old form with the new form wherever possible. You can consult the [Scope](Scopes) docs for a fuller description of how things work now. Over the next few sections, we'll look at some of the more critical changes that might affect your code.

#### Element References
* `getElement: ()-> return svgElement` and calls to `getElement()` have been removed. You can get a reference to the element associated with a scope by using the `@element` scope property, though you'll probably never ever need to do this.
* Your Symbol definition function used to take an argument named `svgElement`. This is now just `element`. You'll probably never need to use it.

#### Transform
`scope.transform` was removed. Instead of `scope.transform.x` you'll now say `@x` or `@y = 100`.

`scope.transform.angle` is now `@rotation`. `scope.transform.turns` was removed because nobody ever used it (even though it was WAY nicer than any other method for doing rotation, yo).

In v2, all transform values started out at 0. In v3, we read the transform info from the SVG file. This affects `defPos` values you may have used. For symbols that use a `defPos`, check that the symbol still visually appears in the right position. You might need to tweak the value in your symbol setup function. Eg: `@defPos = @ball.y` for check valves.

#### Style
`scope.style` was removed. Instead of `scope.style.fill` you'll now just say `@fill`. It's also a property, so you'll say `@fill = "#FFF"`.

Instead of using `scope.setPressure()` and `scope.getPressure()` (which were removed) and `HydraulicPressure` (which is now just `Pressure`), you can use the new `@pressure` property to read and write pressure values. For instance, `@pressure = 100` or `@child1.pressure = @child2.pressure` or `@pressure = Pressure.max`. See the docs for more on [[Pressure]].

`scope.setColor()` was removed. You can use either `@fill`, `@stroke`, or `@pressure` depending on your need.

`scope.style.visible` and `scope.style.opacity` are now combined as `@alpha`. You can use numbers: `@alpha = 0.5`. You can use booleans: `@alpha = false` is the same as `@alpha = 0`, and `@alpha = true` is the same as `@alpha = 1`. For more, consult the [Scope](Scopes) docs.

#### Global
`scope.global` has been removed. If you were using it (and you probably weren't), you'll need to remove it and use an alternative approach.


### SVGAnimation
The way animations are defined and run has been simplified. Calls to `SVGAnimation` have been removed. The automated upgrade process has *attempted* to migrate your code to use the [animate](Scopes#animate) scope hook, but it's important to verify that it was successful and that this was the correct choice for your symbol. The other choice is the [tick](Scopes#tick) scope hook. Here's a quick look at the two styles:

```coffee
animate: (time, dt)->
```
The animate function will run every frame, so long as the system is in Animate Mode. When it flips over to Schematic Mode, this function will stop being called.

```coffee
tick: (time, dt)->
```
The tick function will run every frame, regardless of mode.

There's no guarantee of which animation function will run first, or whether parents will run before or after their children. If you need this level of coordination, talk to Ivan. You should also never call these functions yourself (doing so will result in a helpful error). Also note that the argument order is now `time, dt`, whereas it was the reverse in v2. For more detailed documentation, see the [Scope](Scopes#hook-functions) page. 

### Pointer Input
We're now doing controls dynamically. Hopefully, you'll never need to deal with input yourself (because it's f#cking impossible to do properly.. thanks Microsoft & Apple, you uncooperative jerks). Calls to PointerInput have been commented out, so that you can look at what you were trying to accomplish and decide the right way to migrate to [[Control]] calls.

### Flow Arrows
Yeah, these are different too. The upgrade script should have rewritten all your arrows setup code. There's also a new BakeLines script for use on future animations — make sure Ivan got you set up with that. If all goes well, your existing flow arrows should continue to work just fine.

Note that `FlowArrows.SCALE` is now capitalized, to match the other config props.

### Pressure
HydraulicPressure is now just `Pressure`, and it conveniently has all the standard pressure values as properties. Your code has been rewritten to use `Pressure.min` instead of, say, `scope.minPressure` (if that's what you were doing).

### Config
There's a new file in your project source folder named `config.coffee`. This file allows you to customize the GUI of the SVGA. For more, see [[Config]].

### Direct Element Access
If you have `@element` or `@thing.element` anywhere in your code, you'll need to talk to Ivan and figure out something else to use. `element` directly accesses the DOM (which is the active representation of your SVG file in memory in the browser), and this direct access is what causes performance problems. In v3, all DOM access is managed by the Scope system, guaranteeing that it happens in the most performant way possible.

One case where you might see direct `element` access is if you have `element.style` somewhere in your code. For instance, `@thing.element.style["stroke-dasharray"] = "6 6"`. Be on the lookout!

<br>

# Enjoy Your Stay
Hopefully your animation is working nicely again. If not, please talk to Ivan so that he can help you get it all working and then update this guide accordingly.

When your animation has been completely upgraded, tested on all devices, and deployed to LBS, please add it to `Dropbox/CDIG Projects/LunchBox Sessions/v3 SVGA/` and remove the v2 version from `.../LunchBox Sessions/svg-activities/`.

SVGA v3 is a total rewrite, with about 95% of the code having changed since v2. It's probably a good idea to spend some time going through the new docs, cleaning up your existing SVGAs, and getting acquainted with the new system.
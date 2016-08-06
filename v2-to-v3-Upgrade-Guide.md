The goals of the v3 upgrade:

1. Improve touchscreen usability
3. Improve content creation experience
2. Improve performance and technical foundations
4. Lay the foundation for bigger improvements in the future

If you're curious, here's a good visual first-order approximation of the amount of [change in v3](https://github.com/cdig/svga/graphs/contributors).

<br>
# Upgrade Process

### 0. Upgrade Node
First, make sure you're running the [current version of Node](https://github.com/cdig/lunchboxsessions/wiki/Upgrading-Node). You only need to do this once.

### 1. A Fresh Copy of Your Project
Make a copy of the project you'd like to upgrade. As usual, you only need the `source` and `resource` folders. Everything else will be generated automatically. Open Terminal and `cd` into your freshly copied project folder (which should NOT be in Dropbox). You can verify you're in the correct folder by running the `pwd` command.

### 2. Verify That v2 Works
Next, we'll run The v2 Daily Command. Triple-click to select the entire line, copy, and paste into Terminal.

    clear && pwd && rm -rf bower_components node_modules npm-shrinkwrap.json system && for FILE in .gitignore bower.json gulpfile.coffee package.json; do curl -fsSO "https://raw.githubusercontent.com/cdig/svga-starter/v2/dist/$FILE"; done && mkdir system && mkdir system/fonts && cd system && for FILE in activity-begin.coffee activity-start.coffee bottom.kit top.kit _styles.scss _activity.scss; do curl -fsSO "https://raw.githubusercontent.com/cdig/svga-starter/v2/dist/system/$FILE"; done && curl -fsS https://raw.githubusercontent.com/cdig/svg-activity-starter/v2/dist/system/fonts/lato.scss > fonts/lato.scss && cd .. && npm install && bower update && gulp

* Errors? Bugs? Talk to Ivan, and he'll help you decide whether to fix them first, or just go ahead with the upgrade.
* Things look good? Proceed!

### 3. All Sales Final
The upgrade process will rewrite all of your source files, and will delete some files entirely. Here are a few things to watch out for:

* The `materials.kit` file will be deleted. We're not going to include Bill Of Materials in our SVGAs for the time being.
* The `source/standalone/` folder will be deleted. If you were using any of the standalone features (eg: layering a cd-map over your SVG), that won't work anymore. Instead, you should include *everything* inside your SVG.
* If the `source/assets/` folder just contains your main SVG, you're good. If it contains other files, you should manually delete them before upgrading. Again, you should just include *everything* inside your main SVG.
* All SCSS files will be deleted. If you have any SCSS code, it's probably just [copypasta](http://knowyourmeme.com/memes/copypasta) bugfixes that are no longer necessary (pointer cursor, fonts).

If any of these are deal-breakers, talk to Ivan!

### 4. Upgrade
Let's run the v2-to-v3 upgrade command. Triple-click to select the entire line, copy, and paste into Terminal.

    clear && pwd && rm -rf bower_components node_modules node_modules.zip npm-shrinkwrap.json public system && rm -rf source/activity/activity.scss source/activity/materials.kit source/index.kit source/libs.js source/standalone source/svg-activity.json && mv source/**/* source/ && rm -rf source/activity source/assets && cp "`cat ~/.dropbox/info.json | ruby -e "require 'JSON'; puts JSON.parse(ARGF.read)['business']['path'] + '/System/node_modules/svga_v3.zip'"`" node_modules.zip && unzip -oqq node_modules.zip && rm -rf __MACOSX node_modules.zip && for FILE in .gitignore bower.json gulpfile.coffee package.json; do curl -fsSO "https://raw.githubusercontent.com/cdig/svga-starter/v3/dist/$FILE"; done && bower update && curl -fsSO https://raw.githubusercontent.com/cdig/svga/v3/v2-to-v3.coffee && gulp --gulpfile v2-to-v3.coffee && gulp

If the upgrade completes successfully, gulp will run, a browser window will open, and it'll almost certainly be blank or glitchy. Thus ends the automated portion of the upgrade process.


<br>
# Contents May Have Shifted During Flight
A good place to start the manual portion of the upgrade process is in the FLA. Here is a list of things you'll need to delete, redraw, or tweak.

### User Interface & Standard Symbols
The GUI is now completely dynamic. The controlPanel, floating panels, and navOverlay will need to be deleted from your FLA. SVGA will give you an warning if it detects these symbols. You should also remove the Colors Legend and CDIG Live Schematic branding. As a rule of thumb, you probably want to delete everything except mainStage (if you have one).

### Masks
Masks are complex and slow, so this feature has been removed. You'll need to find other ways to achieve the same visual effect. You'll see a message in the console if you have any masks in your SVG. Just delete them from your FLA.

### Pressure Lines
In v2, you needed to convert your lines to fills. In v3, we need those lines to be lines. Sorry! We'll need work together to figure out the best strategy for this (since some things, like connection nodes, will need to work a little differently now).

### Dashed Lines (Pilot, Manifold, etc)
When Flash exports dashed lines, it converts them to fills. 🙄. This causes all sorts of problems. The solution (for now) is to change your dashed line style to a solid line style in Flash, export, and then apply the dash behaviour inside your SVGA code. You'll need to target your dashed lines from code, so make sure they're in a group, separate from any lines that should remain solid.


<br>
# Code
Now, let's look at what's changed in the code.

### #X
You'll see a lot of `#X` comments — those are places where the upgrade script has made changes. Note that it doesn't mark every spot that's changed (because some of them are.. tricky), but it marks as many places as it can.

### Take
The `Take` call at the top of your symbol code has been rewritten. If you're using (eg) FlowArrows, you'll need to add `"FlowArrows"`.

### Defining Symbols
Symbols are now defined using the `Symbol` system. Your code has been rewritten from the old `activity.mySymbol` and `activity.registerInstance("foo", "foo")` form to the new `Symbol "mySymbol", ["foo"]` form.

### Scope
Instead of `scope.thing` you now say `@thing`. Your code has been rewritten to use this new syntax.

A lot of the built-in properties and functions on the scope have changed. The automated upgrade should have replaced the old form with the new form wherever possible. You can consult the [[Scope]] docs for a fuller description of how things work now. Over the next few sections, we'll look at some of the more critical changes that might affect your code.

First, `getElement: ()-> return svgElement` and calls to `getElement()` have been removed. You can get a reference to the element associated with a scope by using the `@element` scope property, though you'll probably never ever need to do this.

#### Transform
`scope.transform` was removed. Instead of `scope.transform.x` you'll now say `@x` or `@y = 100`.

`scope.transform.angle` is now `@rotation`. `scope.transform.turns` was removed because nobody ever used it (even though it was WAY nicer than any other method for doing rotation, yo).

In v2, all positions started out at 0. In v3, we read the position info from the SVG file. This affects `defPos` values you may have used. For symbols that use a `defPos`, check that the symbol still visually appears in the right position. You might need to tweak the value in your symbol setup function. Eg: `@defPos = @ball.y` for check valves.

#### Style
`scope.style` was removed. Instead of `scope.style.fill` you'll now just say `@fill`. It's also a property, so you'll say `@fill = "#FFF"`.

Instead of using `scope.setPressure()` and `scope.getPressure()` (which were removed) and `HydraulicPressure()` (which is now just `Pressure()` and is [much nicer](Pressure)), you can use the new `@pressure` property to read and write pressure values. For instance, `@pressure = 100` or `@child1.pressure = @child2.pressure`.

`scope.setColor()` was removed. You can use either `@fill`, `@stroke`, or `@pressure` depending on your need.

`scope.style.visible` and `scope.style.opacity` are now combined as `@alpha`. You can use numbers `@alpha = 0.5`. You can use booleans — `@alpha = false` is the same as `@alpha = 0`, and `@alpha = true` is the same as `@alpha = 1`. When you read the value, it'll always be a number, but because of [truthy](https://developer.mozilla.org/en-US/docs/Glossary/Truthy)/[falsy](https://developer.mozilla.org/en-US/docs/Glossary/Falsy) this is probably fine for all common use cases (eg: you can say `if @alpha`, you don't need to say `if @alpha > 0`). When the alpha value is 0, the element will be automatically removed from the DOM, and then reinserted when the value is non-zero. This *probably* has a net-positive effect on performance (it depends how often you're doing it, since there's a small cost each time). For more, consult the [[Scope]] docs.

#### Global
`scope.global` has been removed. If you were using it (and you probably weren't), you'll need to remove it and use an alternative approach.


### SVGAnimation
The way animations are defined and run has been simplified. Calls to `SVGAnimation` have been removed. Every symbol supports two styles of animation by default. The automated upgrade process has *attempted* to migrate your code to use the `animate` form, but it's important to verify that it was successful and that this was the correct choice for your symbol.

```coffee
animate: ()->
```
The animate function will run every frame, so long as the system is in Animate Mode. When it flips over to Schematic Mode, this function will stop being called.

```coffee
tick: ()->
```
The tick function will run every frame, regardless of mode.

There's no guarantee of which animation function will run first, or whether parents will run before or after their children. If you need this level of coordination, talk to Ivan. You should also never call these functions yourself (doing so will result in a helpful error). For more detailed documentation, see the [[Scope]] page.

### Pointer Input
We're now doing controls dynamically. Hopefully, you'll never need to deal with input yourself (because it's f#cking impossible to do properly.. thanks Microsoft & Apple, you uncooperative jerks). Calls to PointerInput have been commented out, so that you can look at what you were trying to accomplish and decide the right way to migrate to [[Control]] calls.

### Flow Arrows
Yeah, these are different too. The upgrade script should have rewritten all your arrows setup code. There's also a new BakeLines script for use on future animations — make sure Ivan got you set up with that. If all goes well, your existing flow arrows should continue to work just fine.
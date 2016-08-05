The goals of the v3 upgrade:

1. Improve touchscreen usability
3. Improve content creation experience
2. Improve performance and technical foundations
4. Lay the foundation for bigger improvements in the future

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

If the upgrade completes successfully, gulp will run, a browser window will open, and it'll almost certainly be blank or glitchy. Keep reading to learn about the changes and what you need to do to complete the upgrade.


<br>
# Contents May Have Shifted During Flight
Here's a rundown of *some* of the stuff that's different now. *This is not a complete list — [so many things have changed](https://github.com/cdig/svga/graphs/contributors) that a complete list would be dozens of pages long.* Just test rigorously and you'll be fine.

### FLA: User Interface & Standard Symbols
The GUI is now completely dynamic. The controlPanel, floating panels, and navOverlay will need to be deleted from your FLA. SVGA will give you an warning if it detects these symbols. You should also remove the Colors Legend and CDIG Live Schematic branding.

### FLA: Delete All Masks
Masks are too complex and too slow, so this feature has been removed. You'll need to find other ways to achieve the same visual effect. You'll see a message in the console if you have any masks in your SVG. Just delete them from your FLA and re-export.

### FLA: Re-draw Pressure Lines
In v2, you needed to convert your lines to fills. In v3, we need those lines to be lines. Sorry! You'll need to work with Ivan to figure out the best strategy for this (since some things, like connection nodes, will need to work a little differently now).

### FLA: Re-draw Dashed Lines — Pilot, Manifold, etc
When Flash exports dashed lines, it converts them to fills. 🙄. This causes all sorts of problems. The solution (for now) is to change your dashed line style to a solid line style in Flash, export, and then apply the dash behaviour inside your SVGA code.

### FLA and Code: Controls
First, you need to delete all the user controls from your FLA. Then, you need to change your code to create and use dynamic [Control](Control) symbols.

### Code: defPos
In v2, all positions started out at 0. In v3, we read the position info from the SVG file. This affects `defPos` values you may have used. For symbols that use a `defPos`, check that the symbol still visually appears in the right position. You might need to tweak the value in your symbol setup function. Eg: `@defPos = @ball.y` for check valves.
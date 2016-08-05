<br>
# Develop
Open Terminal and `cd` into your project folder (which should NOT be in Dropbox). You can verify you're in the correct folder by running the `pwd` command.

Triple-click to select the entire line, copy, and paste into Terminal:

    # v3 SVGA (Temporary note for Ivan: This presumes there's a business dropbox somewhere on the machine. If this turns out to be wrong, let's just add a DROPBOX_PATH variable to bashrc or something)
    clear && rm -rf node_modules node_modules.zip && cp "`cat ~/.dropbox/info.json | ruby -e "require 'JSON'; puts JSON.parse(ARGF.read)['business']['path'] + '/System/node_modules/svga_v3.zip'"`" node_modules.zip && unzip -oqq node_modules.zip && rm -rf __MACOSX node_modules.zip && for FILE in .gitignore bower.json gulpfile.coffee package.json; do curl -fsSO "https://raw.githubusercontent.com/cdig/svga-starter/v3/dist/$FILE"; done && bower update && gulp

    # v2 SVGA
    clear && rm -rf node_modules bower_components system && for FILE in .gitignore bower.json gulpfile.coffee package.json; do curl -fsSO "https://raw.githubusercontent.com/cdig/svga-starter/v2/dist/$FILE"; done && mkdir system && mkdir system/fonts && cd system && for FILE in activity-begin.coffee activity-start.coffee bottom.kit top.kit _styles.scss _activity.scss; do curl -fsSO "https://raw.githubusercontent.com/cdig/svga-starter/v2/dist/system/$FILE"; done && curl -fsS https://raw.githubusercontent.com/cdig/svg-activity-starter/v2/dist/system/fonts/lato.scss > fonts/lato.scss && cd .. && npm install && bower update && gulp

    # cd-module
    clear && rm -rf node_modules bower_components && for FILE in .gitignore bower.json gulpfile.coffee package.json; do curl -fsSO "https://raw.githubusercontent.com/cdig/cd-module-starter/v2/dist/$FILE"; done && npm install && bower update && gulp

When the command finishes, it will automatically run gulp, and a browser window will open.

### Troubleshooting

* If your browser says `Cannot GET /` or something similar, just refresh the browser.
* If the daily command fails, take a look at the Terminal for obvious errors. (eg: Did you `cd` to the wrong folder?) If you'd like his help, please **email** Ivan the entire contents of the Terminal window.
* If the browser doesn't seem to be pulling in the changes you make, see if this helps:
    1. Use Chrome instead of Safari.
    1. Keep the Chrome dev tools open while you work.
    1. In the "Network" tab, make sure `Disable cache` is checked.

<br>
# Pre-Deploy

### Checklist for All Content
1. [Aggressively optimize](Asset Optimization), until the `public` folder is less than 5mb.
1. [Test extensively](Cross Browser Testing) on real iOS, Windows, and Android devices.
  * [focus mode](https://github.com/cdig/cd-module/blob/v2/README.md#3-focus-mode) can help.

These two requirements are the most important of all, and they carry a penalty for non-conformance: Your content will be pulled from LBS, and you will be called out on Slack.

### Additional Checks for cd-modules
1. [Color key legend](Module Components) on every page with hydraulic pressure colors.
1. [Icon for the module](Module Icon) — icon.fla in `resources`, icon.svg in `source`.

# Upload
1. Stop gulp.
1. Rename the public folder to a URL-safe `lowercase-with-dashes` variant of your project name.
  * If a previous version of the content is already live on LBS, and you're not quite ready to replace it, name your new version something different — for instance, add `-temp` to the end of the name.
1. Upload the renamed public folder to `/content/v2/` in S3.
  * If you're replacing an existing copy, don't overwrite — delete the old version first, then upload the new version.
1. Add the content to the desired LBS menu.
  * Verify that the Authorization level is correct. Double-check by looking at the color of the button in the menu.
  * Choose the correct **Embed Mode**. When you open the content, you should see a single blue Topbar. If you see zero or two Topbars, you've chosen the incorrect embed mode. Don't use `Redirect`.

Once the upload is completed, you can delete the renamed public folder from your project folder. It'll be regenerated when you next run gulp.

# Finish
1. Post in the #lunchboxsessions Slack channel that you've added some new content. Ivan and Crystal will update LinkedIn/Twitter/LBS Home Page.
1. If your content contains any new and cool art assets, make sure to add them to Hyperzine. Upload reusable SVG Activity components to Hyperzine. Include the FLA, coffeescript, and a screenshot. Name the component "My thing - Library" with Library at the end so we can easily search. Tag with "CoffeeScript" and "SVG Animation" plus any other appropriate tags.
1. Delete everything in your project folder except for `source` and `resources`
1. Move the project folder to the Dropbox. **Do not keep a local copy outside of the Dropbox.**
    * cd-module: `/CDIG Projects/LunchBox Sessions/cd-modules/`
    * SVG Activity: `/CDIG Projects/LunchBox Sessions/svg-activities/`

Other developers may make changes to the finished content in the Dropbox — at any time, without warning — provided they remove the content from Dropbox, make the changes on their local machine, and then return the revised content to the Dropbox (and update LBS/S3 as appropriate).
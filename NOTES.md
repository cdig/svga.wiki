# Upgrade NVM & Node
```
# Remove old NVM, install fresh current version
rm -rf ~/.nvm -rf
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.31.4/install.sh | bash

# CLOSE AND REOPEN TERMINAL

# Install current node
nvm install 6.3.1
nvm alias stable 6.3.1
nvm use stable
npm install -g npm
npm install -g bower coffee-script gulp-cli
```

# The New Daily Command
```
rm -rf node_modules node_modules.zip && cp "`cat ~/.dropbox/info.json | ruby -e "require 'JSON'; puts JSON.parse(ARGF.read)['business']['path'] + '/System/node_modules/svga_v3.zip'"`" node_modules.zip && unzip -oqq node_modules.zip && rm -rf __MACOSX node_modules.zip && for FILE in .gitignore bower.json gulpfile.coffee package.json; do curl -fsSO "https://raw.githubusercontent.com/cdig/svga-starter/v3/dist/$FILE"; done && bower update && gulp
```


# The New v2 Daily Command
```
clear && rm -rf node_modules bower_components system && for FILE in .gitignore bower.json gulpfile.coffee package.json; do curl -fsSO "https://raw.githubusercontent.com/cdig/svga-starter/v2/dist/$FILE"; done && mkdir system && mkdir system/fonts && cd system && for FILE in activity-begin.coffee activity-start.coffee bottom.kit top.kit _styles.scss _activity.scss; do curl -fsSO "https://raw.githubusercontent.com/cdig/svga-starter/v2/dist/system/$FILE"; done && curl -fsS https://raw.githubusercontent.com/cdig/svg-activity-starter/v2/dist/system/fonts/lato.scss > fonts/lato.scss && cd .. && npm install && bower update && gulp
```



# 0. Setup Git && Gitignore
git init && atom .

bower_components
node_modules
public
resources
bower.json
gulpfile.coffee
package.json
v2-to-v3.coffee

git aa && git cim "Init"

# 1. Housecleaning
# 2. Install deps (skips .gitignore)
# 3. Install v2-to-v3.coffee
# 4. Git commit
rm -rf public source/activity/activity.scss source/activity/materials.kit source/index.kit source/libs.js source/standalone source/svg-activity.json system && mv source/**/* source/ && rm -rf source/activity source/assets && true && rm -rf bower_components node_modules node_modules.zip public system && cp "`cat ~/Desktop/.Media\ Menu\ Config.cdig | ruby -e "puts ARGF.read.sub(/.*?\/\/\//,'').sub(/Media.*/,'System/node_modules/svga_v3.zip')"`" node_modules.zip && unzip -oqq node_modules.zip && rm -rf __MACOSX node_modules.zip && for FILE in bower.json gulpfile.coffee package.json; do curl -fsSO "https://raw.githubusercontent.com/cdig/svga-starter/v3/dist/$FILE"; done && npm rebuild node-sass && bower install && true && curl -fsSO https://gist.githubusercontent.com/ivanreese/f3779a3f23d07c66a095d5ed863dfe38/raw/6a672bc86b052a5d5ab4760339bd50b56760d6d2/v2-to-v3.coffee && true && git aa && git cim "Cleanup"

# 5. Run v2-to-v3
git checkout -- . && gulp --gulpfile v2-to-v3.coffee && gulp

***
### SVGA v4.1 Developer Documentation

This page is a technical reference for everything in SVGA. Do a "find on page" in your browser to quickly look things up. If something is missing, let me know!

<br>

* [Files & Folders](#files--folders)
  * [Project Structure](#project-structure)
  * [Config](#config)
* [Features](#features)
  * [Dev Mode](#dev-mode)
  * [HUD](#hud)



<br><br>

# Files & Folders

<br>

### Project Structure
To get started with a new or existing SVGA, follow the [Content Lifecycle](https://github.com/cdig/lunchboxsessions/wiki/Content-Lifecycle) docs.

Inside your SVGA project folder, you'll find a bunch of different files and subfolders, depending on which `cdig` commands you've run. Here are the files and folders you'll be working with directly:

* The `source` folder is where you'll build your animation.
  * The only stuff that should go inside the `source` folder is stuff that's actually used by the SVGA.
  * Files like `my-symbol-OLD-VERSION.coffee` or `notes.txt` should be stored in the `resources` folder.
* The `resources` folder is where you'll put files that are related to the production of your animation, but aren't actually used in the animation itself.

Here's a list of all the files that might appear, with brief details about what they do:
```
your-project-folder
├─ cdig.json             # Metadata used by the cdig tool
├─ deploy                # Compiled files used to upload the animation to S3 & LBS
├─ node_modules          # Dependencies used to compile the animation
├─ package.json          # Metadata used to download node_modules
├─ public                # Compiled files used to develop & preview the animation
├─ resources             # Author files that aren't used in the animation
├─ source                # Author files that are compiled into the animation
│  ├─ config.coffee      # Default configuration settings for your animation
│  └─ symbol.coffee      # Starter symbol generated when creating a new animation
└─ yarn.lock             # Metadata used to download node_modules
```

<br>

### Config

The `source/config.coffee` file gives you high-level control over some of the systems in SVGA. Here are the properties you can customize.

#### background
* `true` will show the Background slider in the settings panel, allowing the user to adjust the background color. The default will be a blue-tinted light grey, or whatever setting was last used on this computer.
* `false` will make the background color transparent, which is useful for simple animations embedded into a cd-module.
  * For obvious reasons, this causes problems when you're using `BackgroundCover` elements.
* You can also type in a custom color, like `#0063be`.

#### settings
* `true` will show the settings button
* `false` will hide the settings button, which is desirable for simple animations embedded into a cd-module

#### nav
* `true` will allow the user to navigate the graphic using the mouse, keyboard, and touch.
* `false` disables navigation.
	* When embedded into a cd-module, this property is ignored and `false` is always used.

#### meta
The meta property contains two sub-properties, which together let you add metadata to be displayed in the settings panel. Both of these sub-properties are arrays of strings, where each string is a line of text. The reason we use arrays is because SVG can't do text wrapping, so instead you get to specify how your text should wrap.

* `title` is the title of this animation.
* `info` is the any additional info you'd like to include, such as a drawing number for reference, or a revision date or number.

#### controlPanel
This property isn't included in the new project defaults, though it'll show up in older projects. The control panel is now a lot more intelligent — it'll try a bunch of different layouts and orientations, and pick whichever one will make your content render the largest. Please don't use this config property any more. If you do feel like you need to use it, talk to me first.

For reference...
* `vertical` is an optional boolean that forces the control panel into one of its two orientation modes. When unset, the system decides intelligently based on the shape of the content and available space.
* `x` and `y` set the position of the control panel. There are known issues if these properties are set. (For example, the [popover](#popover) control will not work if these are set).


#### Config When Embedding
If you're embedding your SVGA into a cd-module, the `x-` attributes you add to your `<object>` tag override those specified in the config file. For more info, see the cd-module docs on [SVGA Configuration](https://github.com/cdig/cd-module/wiki#svga-configuration).

<br><br>

# Features

<br>

### Dev Mode
Dev mode can be activated in several ways:
* When the URL contains a port (eg: `localhost:3000`)
* When a `?dev=true` query param is added to the URL.
* When `window.config.dev` is set to `true`
  * Please don't do this. It's only for advanced debugging.

Currently there's only one special feature available during development: the [HUD](#hud).

### HUD
>```coffee
>Take "HUD", (HUD)->
>```
The HUD is a little display in the top left corner that makes it easy to see live-updating information about your animation, perfect for debugging.

In the example below, `powerLevel` is a number that just keeps climbing up and up. We can keep an eye on it (to see if it gets over 9000, perhaps) using the HUD:

```coffee
# In your animation update code
powerLevel++

HUD "Power Level": powerLevel
```

When we call `HUD`, we feed it a name (`"Power Level"`) and a value to show next to that name (whatever is currently stored in the `powerLevel` variable).

You can set multiple values like this:

```coffee
HUD "Shields": shieldPower
HUD "Phasors": phasorPower
HUD "Speed": warpPower
```

In addition to your custom values, two values are always displayed: Nodes and FPS.

#### Nodes
The Nodes count gives you a _rough_ indication of how complex your SVG graphic is, by counting the number of distinct elements are present in the element hierarchy. The more nodes you have, the more likely it is you'll have a performance problem. Of course, it's possible to have a low node count and still run into performance problems (eg. from gradients, transparencies).

#### FPS
This shows you how quickly or slowly your animation is running.
<br>
Here's a quick summary of what SVGA does when you run The Daily Command. We skip a lot of unimportant details, naturally.

## Load Dependencies
The Daily Command grabs a zip file of node_modules from the Dropbox, and unzips it into your project folder. (This saves a lot of time compared to the alternative, where it downloads each of the ~thousand dependencies one-by-one). Then, The Command runs a `bower update` to download the latest versions of the SVGA system code from Github. Finally, it runs `gulp`, which uses the tools in node_modules to combine and compile the libraries in bower_components and your source files.

## Gulp Compiles The SVGA

#### Prettify Source SVG
Gulp rewrites the SVG file in your source folder, removing some Flash garbage and reformatting the file so that it's much nicer to read. As the author of an SVGA, you're required to be familiar with the structure of the SVG file, so this step should make your life a bit easier.

#### Compile
Gulp deletes your `public` folder to avoid stale data. It grabs all your symbol code and compiles it into JavaScript. Then gulp opens the prettified source SVG file, injects your compiled symbol code and SVGA system code, and saves the SVG to a new `public` folder. Gulp also copies a file named "wrapper.html" from `bower_components` to `public`, automatically adding the filename of your SVG to an `<object>` tag.

#### Watch & Serve
Gulp watches the `source` folder. Whenever a file changes, it re-runs the **Compile** step. It also fires up a web server, and then asks your browser to open server URL, which automatically loads `public/wrapper.html`.

## The Browser Runs Your SVGA

#### Load
The browser loads the wrapper.html file, which loads the SVG file. Once the *entire* SVG file has downloaded, the browser will start to run JavaScript. This is why it's important to keep the SVG file small — otherwise, the user will be staring at a blank screen for quite a long time.

#### Take & Make
This is the first code that runs. Other code will use it to say, "I am a thing!" or "I need a thing!", and Take & Make will make sure that they all execute in the right order.

#### SVGA Initializes
Now the SVGA-specific code starts to run. Recall that wrapper.html loaded the SVG file. When Flash saved the SVG, it generated a `<g id="instanceName">` for each of your symbol instances. SVGA scans the SVG file, looking for these elements. SVGA will also do some cleanup and reorganization of the SVG file. (It'd be nice if Gulp could do this, but I haven't figured out how.)

#### Build Scopes
Next, SVGA will take all the elements it found with `id` instance names, and pair them up with the symbol definitions you created. Whenever it finds a match, it'll run your symbol code on that element. Your symbol code creates a scope object. SVGA adds some built-in functionality to that scope object.

#### Error Checking
SVGA will do a quick health-check on the scope, to make sure that you haven't asked it to do anything bad. If it finds something fishy, it'll throw a descriptive error, to cut down on the number of `Undefined is not a function`-style cryptic errors you might get later on. If you see an error message that includes a `^` symbol, look at the line above the error message to see the element/scope/object referred to by the error message.

#### Setup
Once all the scope objects have been built, SVGA will run the `setup: ()->` function for each scope. It starts with the deepest children, working gradually up the hierarchy. The "root" symbol is the last to be set up.

#### GUI
After all your scopes are ready, SVGA will run through a similar process to set up the GUI. It activates a few subsystems, like Flow Arrows and Controls.

#### Controls
When your scope was set up, you may have added a few `Control` instances. The Controls system now builds GUI elements for them. These work very similarly to the element->symbol->scope process described above. Control SVG graphics and symbol code is created in a separate project. When Gulp compiles your SVGA it injects the graphics and code from that project into your SVG, so that they're readily available.

#### Finished
The scopes and GUI have been built. SVGA starts running a requestAnimationFrame loop to drive your code, and finally sets the SVG graphic to be visible on screen.
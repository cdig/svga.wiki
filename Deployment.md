When you're just finishing work on an SVGA, here are the things you'll want to do and double-check to ensure the user has the best learning experience.

## Quality Assurance

* Make sure your Highlights and any custom GUI elements conform to the (restrictions on touch input)[Input#restrictions-on-touch-input].
* Spend a bit of time playing with your SVGA on the iPad *and* on the Windows touchscreen. It should be as easy to figure-out when using touch as it is when using a mouse. Chances are good that by the time you next update this animation, the majority of people will be using it on a touchscreen (if not a smartphone).
* While playing with your animation on the office iPad, keep an eye on the FPS indicator in the top left. If it ever drops below 10 FPS, your animation is too complex and should be simplified. **If it drops below 5 FPS at all, it is not fit for deployment to LBS and must be simplified.** No exceptions. Ivan can help by analyzing the graphic and code and telling you which aspects should be simplified. (It's a good idea to reach out to me as early in the process as possible, since I might be able to find places in the framework where a bit of extra performance can be squeezed out, freeing you from the pain of redoing your art or code).
* Remove all `console.log` statements.
* Run `gulp deploy`, detailed below.
* Check the size of your .svg file, and make sure it's **less than 500kb**, which is the limit for SVGAs. Animations which are greater than 500kb are not fit for deployment to LBS and must be simplified. No exceptions.

there's one final step you should take before adding it to a module or uploading to LBS. Stop gulp, then run `gulp deploy`. The command will run for a second or two, then finish unceremoniously. The .svg file in your public folder will now be around 30% smaller than it was before!

### Why?
There are some very powerful optimizations that can be applied to your project, but they reshape your code beyond all recognition. If gulp were applying these optimizations all the time, then whenever you hit an error the information about the error would be totally nonsensical. So instead, we have the optimizations off while you work so that you get more helpful errors, and then you run this command when you've finished work and are ready to deploy.


### One last thing...
Before you deploy, be sure to check your SVGA on the office iPad. If the FPS drops below 10 for more than a brief moment, your animation is too slow and you need to simplify the graphic. Feel free to ask for help with this.
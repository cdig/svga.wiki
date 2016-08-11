When you've finished work on your SVGA, there's one final step you should take before adding it to a module or uploading to LBS. Stop gulp, then run `gulp deploy`. The command will run for a second or two, then finish unceremoniously. The .svg file in your public folder will now be around 30% smaller than it was before!

### Why?
There are some very powerful optimizations that can be applied to your project, but they reshape your code beyond all recognition. If gulp were applying these optimizations all the time, then whenever you hit an error the information about the error would be totally nonsensical. So instead, we have the optimizations off while you work so that you get more helpful errors, and then you run this command when you've finished work and are ready to deploy.


### One last thing...
Before you deploy, be sure to check your SVGA on the office iPad. If the FPS drops below 10 for more than a brief moment, your animation is too slow and you need to simplify the graphic. Feel free to ask for help with this.
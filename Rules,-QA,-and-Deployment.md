When you're just finishing work on an SVGA, here are the things you'll want to do and double-check to ensure the user has the best learning experience, and to ensure you're not breaking any of the technical rules for LBS content.

<br>
# Rules

### File Size
No deployed SVGA may be larger than 500kb. [More info](#help-my-svga-is-too-big).

### Performance
No deployed SVGA may drop below 5 FPS on the office iPad. [More info](#help-my-svga-is-too-slow).

### Touch Affordance
All touchable elements must be obviously touchable. [More info](Input#restrictions-on-touch-input).

### Touch Size
No touchable element may be smaller than 48 pixels on a side. [More info](Input#restrictions-on-touch-input).

These rules aren't arbitrary — they're thoroughly researched. They also err on the side of being too lenient. If we really wanted to ensure a *passably good* user experience, then (eg) the minimum frame rate would be 15 FPS. If you author content that comes right up to the line on these rules, your content is going to be technically unusable for a portion of our customers. If you deploy an SVGA that breaks these rules, it will be pulled from LBS.

<br>
# Quality Assurance

1. Make sure your Highlights and any custom GUI elements conform to the [restrictions on touch input](Input#restrictions-on-touch-input).
1. Spend a bit of time playing with your SVGA on the iPad *and* on the Windows touchscreen. It should be as easy to figure-out when using touch as it is when using a mouse. Chances are good that by the time you next update this animation, the majority of people will be using it on a touchscreen (if not a smartphone).
1. While playing with your animation on the office iPad, keep an eye on the FPS indicator in the top left. If it ever drops below 10 FPS, your animation is too complex and should be simplified. **If it drops below 5 FPS at all, it is not fit for deployment to LBS and must be simplified.** No exceptions.
1. Remove all `console.log` statements.
1. Run `gulp deploy`, detailed below.
1. After running `gulp deploy`, check the size of the .svg file in your public folder. **It must be less than 500kb**. Animations which are greater than 500kb are not fit for deployment to LBS and must be simplified. No exceptions.

### Help: My SVGA is Too Slow
Ivan can help by analyzing the graphic and code and telling you which aspects should be simplified. (It's a good idea to reach out to me as early in the process as possible, since I might be able to find places in the framework where a bit of extra performance can be squeezed out, freeing you from the pain of redoing your art or code).

### Help: My SVGA is Too Big
Ivan can help by analyzing the graphic, telling you which elements should be simplified. Perhaps Flash included some extra junk in your SVG file that can be stripped out entirely. Perhaps there's a graphical effect you've drawn by hand that could be more efficiently be generated dynamically at runtime. That said, the most likely culprit is a lot of visually small elements that contain an excessive amount of geometric detail. Be on the lookout for tiny rounded shapes that could be drawn more simply.

<br>
# Gulp Deploy
Stop gulp, then run `gulp deploy`. The command will run for a second or two, then finish unceremoniously. The .svg file in your public folder will now be around 30% smaller than it was before!

### Why?
There are some very powerful optimizations that can be applied to your project, but they reshape your code beyond all recognition. If gulp were applying these optimizations all the time, then whenever you hit an error the message would be totally nonsensical. So instead, we have the optimizations off while you work so that you get more helpful errors, and then you run this command when you've finished work and are ready to deploy.
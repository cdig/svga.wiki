<br>
# Rules
If you deploy an SVGA that breaks these rules, you'll be asked to pull it from LBS until it's fixed.

### File Size
> No deployed SVGA may be larger than 500kb. [More info](#help-my-svga-is-too-big).

### Performance
> No deployed SVGA may drop below 5 FPS on the office iPad. [More info](#help-my-svga-is-too-slow).

### Touch Affordance
> All touchable elements must be obviously touchable. [More info](Input#restrictions-on-touch-input).

### Touch Size
> No touchable element may be smaller than 48 pixels on a side. [More info](Input#restrictions-on-touch-input).

These rules aren't arbitrary — they're thoroughly researched. They also err on the side of being lenient. If we really wanted to ensure a *passably good* user experience, then (eg) the minimum frame rate would be 15 FPS. If you author content that comes right up to the line on these rules, your content is going to be unusable for a portion of our customers.

<br>
# Quality Assurance
In addition to the above rules, here are a few things to check or do just before you put a fork in your SVGA.

1. Spend a bit of time playing with your SVGA on the iPad *and* on the Windows touchscreen — the way they each work is quite a bit different. Your SVGA should be as easy to figure out when using touch as it is when using a mouse. Chances are good that by the time you next update this animation, the majority of people will be using it on a touchscreen (if not a smartphone).
1. Remove your `console.log` statements. They have a slight performance cost, and they make it harder for Ivan to work on other systems in and around your content.
1. Run `gulp deploy`, detailed below.
1. Follow the [Deploy](https://github.com/cdig/lunchboxsessions/wiki/Content-Lifecycle#pre-deploy) steps in the Content Lifecycle.

<br>
# Gulp Deploy
Stop gulp, then run `gulp deploy`. The command will run for a second or two, then finish unceremoniously. The file in your public folder will now be around 30% smaller than it was before! It'll have a `.min.html` extension, so that you know it's been "minified" by the deploy process.

### Why?
There are some very powerful optimizations that can be applied to your project, but they reshape your code beyond all recognition. If gulp were applying these optimizations all the time, then whenever you hit an error the message would be totally nonsensical. So instead, we have the optimizations off while you work so that you get more helpful errors, and then you run this command when you've finished work and are ready to deploy.

<br>
# Do Not Collect $200
If your SVGA is breaking the rules, here are some recommendations for how to fix it.

### Help: My SVGA is Too Slow
Ivan can help by analyzing the graphic and code and telling you which aspects should be simplified. (It's a good idea to reach out to me as early in the process as possible, since I might be able to find [places](https://github.com/cdig/svga/blob/v3/pack/tools/input.coffee#L121) in the SVGA framework where a bit of extra performance can be squeezed out, freeing you from the pain of redoing your art or code). That said, the most likely culprit is a lot of visually small elements that contain an excessive amount of geometric detail. Be on the lookout for tiny rounded shapes that could be drawn more simply. Flash does a poor job of generating efficient SVG files, so the sooner you switch to Illustrator the better.

### Help: My SVGA is Too Big
First, make sure you're measuring the size of the SVG in your public folder *after* running `gulp deploy`. If you're still over the 500kb limit, Ivan can help by analyzing the graphic and telling you which elements should be simplified. Perhaps Flash included some extra junk in your SVG file that can be stripped out entirely. Perhaps there's a graphical effect you've drawn by hand that could be more efficiently be generated dynamically at runtime. That said, the most likely culprit is a lot of visually small elements that contain an excessive amount of geometric detail. Be on the lookout for tiny rounded shapes that could be drawn more simply.
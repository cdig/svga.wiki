<br>
SVGA is pretty big. Over 2000 lines of code, hundreds of concepts, and around 40 discrete subsystems.

This is a separate wiki dedicated just to SVGA, to provide extensive documentation for it without overwhelming the LBS wiki.

You know the deal: navigate using the right-hand sidebar. You are encouraged to make any edits you see fit. Bonus points if you post a link in #coders on Slack with a link to the changed page.

<br><br>
The docs are broken up into several sections. **Basic** covers material you'll need to know to skillfully code SVGA projects. **Intermediate** includes the systems you might reach for if you want to do something fancy in your animation, and the basic [Scope](Scopes) features aren't cutting it. **Advanced** systems will only be used when you want to create your own [Controls](Control), GUI elements, or dynamic graphics. The advanced tools should not be used in normal projects. They aren't stable and may change at any time, breaking your code. Litmus test: If you can understand the source code for these tools, then you're ready to use them.

<br><br>
You'll find a lot of pages that start with something like this:
> ### Power ----•••••- Ease
>```coffee
>Take "Tween", (Tween)->
>```

First, the header shows where this feature sits on the ease-power spectrum. The number of black dots gives you a relative sense of how much this feature does (more dots = more functionality), and the position of the dots shows how much programming experience you'll need to make effective use of that functionality. Second, the header shows you the name to use with [Take](https://github.com/cdig/take-and-make#take--make) so you can reference this feature in your code.
<br>

#### THIS IS AN ARCHIVED REFERENCE FOR IVAN
You shouldn't need to read these docs or use this subsystem in your SVGAs.

---

<br>

Input offers normalized Mouse and Touch event handling. This is a low-level tool, intended for advanced use only. It's strongly recommended that this tool not be used directly in content, for a number of reasons (perf, discoverability, cross-browser quirks, etc). When it doubt, ask Ivan.

For cases where this tool should be used (eg: when [making a Control](Making-Controls), here's how you'd use it.
```coffee
Input elm,
  down: ()-> console.log "down"
  click: ()-> console.log "click"
  moveOther: ()-> console.log "moveOther"
```

<br>

# Handlers
Because there are so many different input states you might want to respond to, Input offers a ton of events that you can attach a handler to. Here's a table showing all the different events, and what state transition (indicated with **a->b**) they each represent.

Event Name   |   Button         |   Position |   Location  | Changed  | Touch?
-------------|------------------|------------|-------------|----------|-------
down         | **up->down**     |   p        |   in        | button   | yes
up           | **down->up**     |   p        |   in        | button   | yes
move         |   up             | **p->p'**  |   in        | position | no
drag         |   down           | **p->p'**  |   in        | position | yes
moveOut      |   up             |   p        | **in->out** | location | yes
dragOut      |   down           |   p        | **in->out** | location | yes
downOther    | **up->down**     |   p        |   out       | button   | yes
upOther      | **down->up**     |   p        |   out       | button   | yes
moveOther    |   up             | **p->p'**  |   out       | position | no
dragOther    |   down           | **p->p'**  |   out       | position | yes
moveIn       |   up             |   p        | **out->in** | location | yes
dragIn       |   down           |   p        | **out->in** | location | yes
click        | **up->down->up** | **p->p'?** |   in        | multiple | yes
miss         | **up->down->up** | **p->p'**  | **in->out** | multiple | yes

These events are all mutually exclusive. For instance, `move` will not fire when a `drag` occurs.

<br>

# State Object
Each Input handler is given the event object dispatched by the browser for the current event, plus a state object. The state object holds a ton of useful data about the state that has been built-up over the entirety of the current interaction. To see what this map contains, check the source code.


<br>

# Restrictions on Touch Input

### Size
**Elements must be 48 pixels wide and tall, or greater, in order to be reliably tappable.**

You can easily gauge this size visually by looking at a button in the Control Panel, which will be 48 pixels tall. In addition to making an element greater than 48 units wide and tall, you should also leave a bit of extra space around the element so that the user is less likely to accidentally interact with the wrong element.

Highlight elements are granted a [slight exception](Highlight#exceptions) to this rule.

### Affordance
**The correct way to teach the user that a GUI element is interactive is by making it look like it will respond when touched.**

There are a thousand ways to do this, and if you spend any amount of time playing around in the iOS user interface you'll see a ton of great examples. What you will not see is a giant arrow labeled "Tap Here", pointing to the interactive element. That paradigm is bad; let's not do that. If you have a choice between...
* making something look like a real world object, but in a way that doesn't make it obviously touchable, and
* making something look like a standard GUI element like a button or slider...

...you must choose the latter. It's not good enough to pick the former, and then add some textual annotation that tells the user what to do.

Highlight elements are granted a [slight exception](Highlight#exceptions) to this rule.

<br>

# Quirks & Bjorks
Here's some stuff to think about.

### Move Events on Touch Devices
The `move` and `moveOther` events don't ever fire on touch input (obviously), but `moveIn` and `moveOut` might (be sure to test). Why? When the user taps a element, and then taps outside the element, the element might fire a `moveOut` event on the second tap. Here's what that'd look like:

```
# User presses down on the element with their finger
moveIn
down
# User lifts their finger up
up
click
# User presses their finger elsewhere on the screen
moveOut
downOther
# User lifts their finger
upOther
```

Again, be sure to test. This behaviour may have changed due to recent revisions to Input.

### TouchMove Queries
In order to make dragOut, dragIn, and a bunch of related events work on touch devices, we need to do a DOM query on every single `touchmove`. To make this not *utterly* terrible, we restrict the behaviour of dragIn to only apply to the element that was initially tapped. During the first touchMove, we determine which element is being tapped, and "capture" that element. On subsequent moves, we only do the DOM query on that element. This means you *can* tap, dragOut of the element, then dragIn to the same element, and then (say) release for a click. This means you *cannot* tap, and then dragIn to some other element — that element's dragIn callback just won't fire.

This behaviour is only minimally tested, and might not be optimal, so beware of bugs and undocumented recent revisions to Input.

### Up Before Click
The `click` and `miss` events fire *after* the `up` and `upOther` events.

### ClickOutside? MissOutside?
If you can think of good names for the inverse of `click` and `miss` — that is, a click that starts outside and then either ends outside or ends inside — then we can also add those events.
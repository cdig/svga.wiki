> ### Power ---•••---- Ease
>```coffee
>Take "Input", (Input)->
>```

Input offers normalized Mouse and Touch event handling. This is a low-level tool, intended for advanced use only. It's strongly recommended that this tool not be used directly in content, for a number of reasons (perf, discoverability, cross-browser quirks, etc). When it doubt, ask Ivan.

For cases where this tool should be used (eg: when [making a new Control](Making-Controls), here's how you'd use it.
```coffee
Input elm,
  down: ()-> console.log "down"
  click: ()-> console.log "click"
  moveOther: ()-> console.log "moveOther"
```

<br>
# Supported Handlers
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

# State Object
Each Input handler is given the event object dispatched by the browser for the current event, plus a state object. The state object holds a ton of useful data about the state that has been built-up over the entirety of the current interaction. To see what this map contains, check the source code.

<br>
# Quirks & Bjorks

Here are some edge cases to watch out for:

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

### TouchMove Performance
In order to make dragOut, dragIn, and a bunch of related events work on touch devices, we need to do a DOM query on every single `touchmove`. Also, Input doesn't currently do any event delegation, so we might end up doing a metric ton of queries per `touchmove`. This.. uhh... *might* be terrible for perf? It'll be super-important to keep an eye on this.

### Up Before Click
The `click` and `miss` events fire *after* the `up` and `upOther` events.

### ClickOutside? MissOutside?
If you can think of good names for the inverse of `click` and `miss` — that is, a click that starts outside and then either ends outside or ends inside — then we can also add those events.
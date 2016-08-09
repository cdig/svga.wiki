> ### Power ---•••---- Ease
>```coffee
>Take "Input", (Input)->
>```

Input offers normalized Mouse and Touch event handling.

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
miss         | **up->down->up** | **p->p'**  | **out->in** | multiple | yes

These events are all mutually exclusive. For instance, `move` will not fire when a `drag` occurs. That said, here are some edge cases to watch out for:

### move & moveOther
These two don't fire on touch devices. However, `moveIn` and `moveOut` do fire. When the user taps a button, and then taps outside the button, the button will fire a `moveOut` event on the second tap. Here's what that'd look like:

```
# User presses down on the button with their finger
moveIn
down
# User lifts their finger up
up
click
# User presses their finger elsewhere on the screen
moveOut
downOther
# User lifts their finger up
upOther
```

# up then click, upOther then miss
The `click` and `miss` events fire AFTER the `up` and `upOther` events.
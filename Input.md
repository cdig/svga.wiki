> ### Power ---•••---- Ease
>```coffee
>Take "Input", (Input)->
>```

Because there are so many different Input states you might want to respond to, Input supports a ton of handlers. Here's a table showing all the different handlers, and what state transition (indicated with a **a->b**) they represent.

Name         |   Button         |   Position |   Location  | Changed  | Touch?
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

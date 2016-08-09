> ### Power ---•••---- Ease
>```coffee
>Take "Input", (Input)->
>```

Here's a table showing all the different Input handlers, and what state transition (indicated with a `->`) they represent.

Name         | Changed  | Button        | Position | Location | Touch?
-------------|----------|---------------|----------|----------|------
down         | button   | up->down      | p        | in       | yes
up           | button   | down->up      | p        | in       | yes
move         | position | up            | p->p'    | in       | no
drag         | position | down          | p->p'    | in       | yes
moveOut      | location | up            | p        | in->out  | yes
dragOut      | location | down          | p        | in->out  | yes
downOther    | button   | up->down      | p        | out      | yes
upOther      | button   | down->up      | p        | out      | yes
moveOther    | position | up            | p->p'    | out      | no
dragOther    | position | down          | p->p'    | out      | yes
moveIn       | location | up            | p        | out->in  | yes
dragIn       | location | down          | p        | out->in  | yes
click        | multiple | up->down->up  | p->?     | in       | yes
miss         | multiple | up->down->up  | p->?     | out->in  | yes

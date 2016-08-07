> ### Power ------••-- Ease
>```coffee
>Take ["Action", "Reaction"], (Action, Reaction)->
>```

Action and Reaction allow you to send and receive messages. You use `Reaction` to listen for messages, and `Action` to broadcast them.

```coffee
Reaction "Help Me Obi-Wan", ()-> console.log "Who is she? She's beautiful."

# Elsewhere
Action "Help Me Obi-Wan"
```
In the above example, we first create a Reaction. It will run a function whenever the message "Help Me Obi-Wan" is broadcast. Later, we use Action to broadcast that message, which causes the function to run.

### Wait.. Isn't This Just Events?
You're not crazy for thinking this sounds an awful lot like Events. Action/Reaction *is* an event system, but it has a few benefits over the standard event system in the browser. It's faster, easier to use, and free from cross-browser quirks.

### Sending Data
Let's have another example. Imagine each line lives in a wildly separate part of the system, such that you want them to be able to communicate without having to directly call one another.
```coffee
Reaction "Do Math", (a, b)-> console.log a + b
Reaction "Do Math", (a, b)-> console.log a * b
Action "Do Math", 2, 4
Action "Do Math", 5, 0
```
In the browser console, you'd see:
```
6
8
5
0
```
So unlike normal events, which make it a PAIN to send data, Action and Reaction are designed to make sending data easy. This is a superpower, and for this reason much of SVGA is built on top of Action and Reaction.

### Relationship with Take & Make
Action and Reaction are synchronous and do not offer any temporal guarantees. Take and Make are asynchronous and offer strong temporal guarantees. Action/Reaction and Take/Make are similar in purpose, so it's worthwhile to understand the differences and select which one is most appropriate. For instance, Take/Make have "exactly once" messaging semantics, where Action/Reaction are designed for multiple broadcasts of the same message. Take/Make are order independent, whereas Actions will only trigger preexisting Reactions.
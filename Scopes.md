*The second argument is its description, and after that is a very old town full of witch legends.* <br> - [The Doom that Came to Puppet](http://thedoomthatcametopuppet.tumblr.com)

<br>
### Basic Explanation
A **Scope** is an object that represents a single instance of a [Symbol](Symbols). It contains functions and data, and is directly connected to a single graphic element in the SVG.

### How Scopes Are Created
Scopes are created from your Symbol code.

1. The browser loads your SVGA.
2. Each Symbol's code includes an array of [instance names](Symbols#instance-names).
3. The SVGA system scans the SVG file.
4. For every `<g>` element, SVGA looks at the `id`, comparing it to the list of instance names provided by the Symbols.
5. SVGA will run the Symbol code once per element, which creates a new Scope object.
6. The SVG element and Scope object are tightly linked together.
7. The Scope object is populated with [Magic Properties](#magic-properties), and [Hook Functions](#hook-functions) are set up accordingly.
8. After all the Scopes have been created, SVGA will run all the Scope [setup](#setup) functions.
9. The beatings continue until morale.... I mean, the SVGA is ready to go!

For reference, here's a [Symbol](Symbols) definition with quick comments about the Scope. Detailed reference to follow.

```coffee
Take ["Symbol"], (Symbol)->
  Symbol "SymbolName", ["elementID", "otherElementID"], (element)->
    
    # Every symbol must return a scope object.
    return scope =
      
      # Standard Practice: put scope properties first

      pos: 0                     # You can add as many properties as you want.
      defPos: 0                  # Remember to use colon, not equals.
      
      # Standard Practice: put the setup function above all other functions

      setup: ()->                # `setup` is a Hook Function provided by SVGA.
        @reset()                 # It's safe to refer to stuff defined above AND below.
      
      # Standard Practice: other scope functions come after setup
      
      reset: ()->
        @setPos @defPos
      
      setPos: (value)->
        @pos = value             # This is how you update a scope property.
        for c in @children       # `children` is a Magic Property.
          c.update()             # Call update() on each child scope.
```


<br>
# Hook Functions
There are a few special names you can use when declaring a function on the scope. The SVG Activity framework will call these functions in particular circumstances, if they exist. We refer to these functions as "hooks" because they let you _attach_ some custom code to a particular part of the framework, kinda like the framework has little hooks that you can hang your code from. To use these hooks, just create a scope function with the correct name. See `setup: ()->` in the example above. All of these are totally optional — you don't need to use any of them.

| Name | What It Does |
|------- |------- |
| [animate](#animate) | Called every frame while the SVGA is in animateMode. |
| animateMode | Called once when the animation enters animateMode. |
| schematicMode | Called once when the animation enters schematicMode. |
| [setup](#setup) | Called once when the animation is first being initialized. |
| [tick](#tick) | Called every frame, with options to turn it off and on. |


### @animate
```coffee
animate: (time, dt)->
```
Called every frame while the SVGA is in animateMode. The function will be given 2 arguments: The time in seconds since the SVGA entered animateMode, and the dt (delta time) since the previous frame. You can use these arguments to do time-based animation, as opposed to frame-based animation.

For a more advanced note about `animate`, see the subsection below named [Don't Try This At Home](#Don-t-Try-This-At-Home), since it applies to both `animate` and `tick`.


### @setup
```coffee
setup: ()->
```
Children will be setup before their parents. Therefore, it's safe to refer to your children, but not your parents.


### @tick
```coffee
tick: (time, dt)->
```
Called every frame. The function will be given 2 arguments: The time in seconds since the SVGA entered animateMode, and the dt (delta time) since the previous frame. You can use these arguments to do time-based animation, as opposed to frame-based animation.

You can manually turn the tick on and off.
```coffee
tick: (time, dt)-> ...

myOtherFunction: ()->
  # The tick function will no longer be called each frame.
  @tick.stop()

  # The tick function will start being called again.
  # Does not reset the `time` value.
  @tick.start()

  # Reset the `time` value to 0.
  @tick.restart()

  # Toggle the tick function on/off.
  # Does not reset the `time` value.
  @tick.toggle()
```

#### Don't Try This At Home
You should not call the tick (or animate) function yourself — doing so will produce an error. If you'd like to have a function that is sometimes called by every frame, but sometimes called manually, extract that into a separate function:
```coffee
tick: ()-> @update()
update: ()-> ...
```
In this example, the `update` function will be called every frame (unless you run `@tick.stop()`), but you can also call `@update()` yourself elsewhere in the code. Be careful, as this can lead to performance problems if you (eg) accidentally call the update() function redundantly:
```
# Parent Scope
tick: ()-> @child0.update()

# Child Scope
tick: ()-> @update()
update: ()-> ... # This code will run twice per frame! Very bad.
```

<br>
# Magic Properties
The `scope` includes a few properties automatically. We call them "magic" because they just _magically appear_ on the scope — you don't need to do anything to include them.

We'll look at them in two groups.

## Scene Graph Properties
These deal with a Scope's place in your scene graph (that is, the hierarchy of scopes that matches the hierarchy of elements in your SVG).

| Name | What It Does |
|--------- |------------- |
| @children | An array of child scopes. It might be empty, but never null. |
| @element | The SVG graphic element corresponding to this scope. Useful for debugging. |
| @id | This is the instance name of the scope. Useful for debugging. |
| @parent | The parent of this scope, if it has one. Null if it doesn't. |
| @root | The root scope, from which all* other scopes descend. |

* Well, most. There are exceptions, but you won't encounter them until you get into some more [advanced topics](#Okay-but-why-have-Scope-at-all?).

## Other Properties
For lack of a better term. These properties are added to 


### @alpha
You can use numbers: `@alpha = 0.5`. You can use booleans: `@alpha = false` is the same as `@alpha = 0`, and `@alpha = true` is the same as `@alpha = 1`. When you read the value, it'll always be a number, but because of [truthy](https://developer.mozilla.org/en-US/docs/Glossary/Truthy)/[falsy](https://developer.mozilla.org/en-US/docs/Glossary/Falsy) this is probably fine for all common use cases (eg: you can say `if @alpha`, you don't need to say `if @alpha > 0`). When the alpha value is 0, the element will be automatically removed from the DOM, and then reinserted when the value is non-zero. This *probably* has a net-positive effect on performance (it depends how often you're doing it, since there's a small cost each time).


<br>
# Default Scope
When an element in your SVG doesn't match any Symbol, it'll be given a **Default Scope** and a default instance name, something like `"child0"`. A Default Scope acts just like any other scope.
```coffee
@child0.x = 20
@child1.fill = "red"
```

<br>
# DOM
Scope instances will add a special attribute to their corresponding element, to ease development. Open your web inspector, and have a look at the Elements tab. Expand the `<object>`, the nested `#document`, and voila, you should see a lot of this:

```html
<g x-name="myInstance" x-symbol="MySymbol" ...>
```

This tells you that the element is an instance of the Symbol `MySymbol` with the instance name `myInstance`. This makes it easy to figure out the name of Default Scopes.

```html
<g x-name="child2" x-symbol ...>
```

This element didn't match any Symbol, so it received a [Default Scope](#Default-Scope) with a default child name, and the `x-symbol` attribute has no value.

So if you want to refer to that element (say, to make it a [pilot line](Symbols#hydraulicline)), you now know what name to use.

Note that these attributes only exist in development. Don't write any code that depends on them.

<br>
# Okay, but, why have Scope at all?
The concept a Scope object gives us a ton of power, because it cleanly separates the SVG graphic and the code/data that controls it. In Flash, the graphics and code were very tightly connected in a 1-to-1 relationship. This made it impossible to do some of the super-advanced things that SVGA now does.

#### Two Trees
The SVG file is a tree of nested graphical elements. Scopes form a tree of nested data and behaviour. We have two trees, that loosely correspond to one another, but are separated based on their purpose. In Flash, we had one tree. The separation of the graphic tree and scope tree gives us control over the way we connect the two. The two trees don't have a 1-to-1 correspondence. Behind the scenes, SVGA can add gaps, duplicate nodes, or make other structural changes in one tree without affecting the other tree. Not possible in Flash.

#### A Tree of Lies, and A Tree of Pictures of Lies
The disconnect between Scope and the SVG graphic is what allowed for the huge performance improvements in v3. The SVGA system code sits in between the two trees, choosing when and what data should pass back and forth between them, so that they never quite know what the other one is doing. It's very much like the SVGA system is passing white lies between the two trees. It's pretty glorious, and a seamless 50x speed improvement is nothing to scoff at.
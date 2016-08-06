> ### Power ------•••- Ease
>```coffee
>Take "Symbol", (Symbol)->
>```

This page describes the deeper features of the `Symbol` function. For a lighter overview of you'll create and use Symbols, see the other [[Symbols]] page.


### How Symbols Create Scopes

1. The browser loads your SVGA.
2. Each Symbol's code includes an array of [instance names](Symbols#instance-names).
3. The SVGA system scans the SVG file.
4. For every `<g>` element, SVGA looks at the `id`, comparing it to the list of instance names provided by the Symbols.
5. SVGA will run the Symbol code once per element, which creates a new Scope object.
6. The SVG element and Scope object are tightly linked together.
7. The Scope object is populated with [Magic Properties](#magic-properties), and [Hook Functions](#hook-functions) are set up accordingly.
8. After all the Scopes have been created, SVGA will run all the Scope [setup](#setup) functions.
9. The beatings continue until morale.... I mean, the SVGA is ready to go!
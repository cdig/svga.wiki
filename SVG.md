> ### Power ••••••••-- Ease
>```coffee
>Take "SVG", (SVG)->
>```

The SVG tool is a thin wrapper around the DOM. It allows you to create and manipulate SVG elements using a nicer (but still low-level) API. It takes care of namespacing, attribute name normalization, attribute VS property normalization, and more. It also implements memoization of attribute and property values, so that unnecessary DOM reads and writes are avoided.

It's a very powerful tool, but the API is still considered slightly unstable, so it's recommended that you not use this outside of SVGA core.
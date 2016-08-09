> ### Power --------•• Ease
>```coffee
>Take "Registry", (Registry)->
>```

The Registry is a tool that lets you register a value with a name, and then retrieve it later. What differentiates this from Take & Make is that the Registry is designed to error out if a new symbol is registered after retrieval has begun. This allows for multiple interdependent systems to initialize in parallel, even if they have interdependencies.

There's probably no reason this would ever be used outside the SVGA core.
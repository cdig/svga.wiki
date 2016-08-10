The [[Scopes]] system has a very nifty extension mechanism called Scope Processors. Almost all of the [Magic Properties](Scopes#magic-properties) and [Hook Functions](Scopes#hook-functions) are implemented as Scope Processors. If you'd like to add a new feature to all Scopes, a Scope Processor is probably the best way to do it.

You can declare a Scope Processor anywhere. The built-in processors are defined in the SVGA framework of course, but a processor could also be added as part of the code of a single SVGA project. Processors register themselves with the [[Registry]], and then each scope that's created is passed through all registered processors.

It's highly recommended that processors do not have mutual dependencies. There's no guarantee that processors will be executed in a particular order, or that a given processor will continue to exist.

Processors should use ScopeCheck to make sure they don't cause a silent name collision.

Scope Processors are so bloody simple that you should just go read the source code for a handful of processors, and then write your own based on what you see. They all live in the [source/scope-processors/](https://github.com/cdig/svga/tree/v3/source/scope-processors) folder of the SVGA framework.
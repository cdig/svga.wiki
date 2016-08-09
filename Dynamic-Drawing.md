If you want to do dynamic drawing in an SVGA, it's recommended (for now) that you attempt to do it by generating and manipulating SVG elements purely with code.

The [[SVG]], [[TRS]], and [[Scope]] tools enable you to create and manipulate new graphics on the fly. They take care of many of the cross-browser compatibility issues, and wrap your DOM calls with several layers of caching to ensure high levels of performance.

The main alternative would be to use a canvas, but that'd require interacting with DOM elements outside the SVG document (because canvas is an HTML element, and you can't embed HTML content inside an SVG in IE). Coordinating multiple documents is probably much more difficult that doing dynamic drawing with generated SVG elements, so you should do the latter (for now).

As the need arises, this document will be expanded with examples and standards.
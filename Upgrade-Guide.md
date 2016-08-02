# v2 -> v3

This update is mainly focussed on improving Live Schematics. It's still totally possible to make other sorts of animations, but it's not as critical that they be updated to v3. Some features have been removed or drastically changed, so it might not be possible to update some animations. We'll work through those on a case-by-case basis.

## Overview of Breaking Changes

#### Bill Of Materials
If you are using the materials.kit file, tell Ivan. By default, that file will be deleted during the upgrade.

#### Standalone HTML/Styles/Scripts
The way standalone animations are made is totally different now. If you were using any of the standalone features (eg: layering a cd-map overtop of your SVG), that won't work anymore.

#### defPos
Because transforms now read their values when loading, things that used to start out at 0 now start out with a different value. This mainly affects `defPos` values. For symbols that use a `defPos`, sure that the symbol still appears in the right position. You might need to tweak the value in your symbol setup function. Eg: `@defPos = @ball.y` for check valves. 

#### Masks
Masks should still work, but we want to remove them and figure out alternatives.
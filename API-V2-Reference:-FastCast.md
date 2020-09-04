# This is obsolete. Visit https://etithespirit.github.io/FastCastAPIDocs/ instead.

FastCast is the root class of the modules and offers the surface level methods required to make it work.

# Constructors
### [Caster][1] FastCast.new()
Construct a new [Caster][1] instance, which represents an entire gun or other projectile launching system.

# Properties
### boolean DebugLogging
If true, verbose debug logging will be used, printing detailed information about what's going on during processing.

### boolean VisualizeCasts
`⚠️ Setting this to true can be severely detrimental to performance and should only be used when debugging!`<br/>
If true, casts will be shown ray-by-ray in the 3D world. Black cones will be used to visualize each ray segment, and red (or green) spheres will be used to show hits. A red cone signifies a raycast that was ignored due to bullet piercing. Green spheres indicate a hit that was ignored for the same reason. Red spheres indicate a cast that hit an object.


[1]: https://github.com/XanTheDragon/FastCastAPIDocs/wiki/API-V2-Reference:-Caster
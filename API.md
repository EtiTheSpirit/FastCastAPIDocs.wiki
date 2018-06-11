# Official API Documentation for FastCast.
### Version 4.0.62

## Properties

**integer** ~~RayLength~~ - _This property has been deprecated and removed. It will no longer do anything._

**[Instance](http://wiki.roblox.com/index.php?title=API:Class/Instance)** IgnoreDescendantsInstance - _This property functions identically to the IgnoreDescendantsInstance parameter of Roblox's [FindPartOnRay](http://wiki.roblox.com/index.php?title=API:Class/Workspace/FindPartOnRay) method of the workspace. Any parts within this instance will be ignored by the ray. __This will not apply if you call with a whitelist or blacklist.__\\_

**float** Gravity - _This value defines how much gravity the projectile is affected by in studs/sec^2. The default value is 0, meaning there will be no gravity._

**[Vector3](http://wiki.roblox.com/index.php?title=API:Vector3)** ExtraForce - _This property will apply force to the ray in world space. This is good for things like wind or other factors that may determine some inaccuracy._

## Functions 


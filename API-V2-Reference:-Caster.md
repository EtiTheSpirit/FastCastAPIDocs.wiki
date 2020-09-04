# This is obsolete. Visit https://etithespirit.github.io/FastCastAPIDocs/ instead.

# Caster
A caster is an object that represents a type of ranged weapon (or whatever the module is representing). It provides a means of firing projectiles as well as keeping track of these projectiles. It is analogous to a gun or other firing mechanism.

# Properties
### *[WorldRoot][9]* WorldRoot
The target [WorldRoot][9] that this Caster runs in by default. Its default value is `workspace`.

# Methods
### *[ActiveCast][8]* Fire(*[Vector3][2]* origin, *Variant<[Vector3][2], number>* velocity, *[Vector3][2]* acceleration, *[Vector3][2]* directionWithMagnitude, *[Instance][5]* cosmeticBulletObject, *[RaycastParams][10]* raycastParams, *[Func][12]<boolean, [ActiveCast][8], [RaycastResult][11], [Vector3][2]>* canPierceFunction)
`⚠️ Ensure your pierce function is as efficient as possible! If it takes longer than a single tick to finish running, FastCast will throw an error.`<br/>

Fires a ray from this Caster. This actively simulated ray ("bullet") is represented as an object referred to as an [ActiveCast][8]. The velocity parameter can either be a number or a [Vector3][2]. If it is a number, it will be in the same direction as `directionWithMagnitude`. Acceleration determines a constant force that is applied to the bullet as it flies. `directionWithMagnitude` represents the direction the bullet will travel (if `velocity` was a number) as well as the maximum distance it can travel.

Most importantly, `canPierceFunction` is a function that takes in the following arguments: 
- Its argument types are: [ActiveCast][8], [RaycastResult][11], [Vector3][2]
- It must return a boolean (true or false).

This first parameter is a reference to the [ActiveCast][8] that fired the function, since this function may be used across many different instances. The second parameter is the result of the latest ray hit that should be checked, and the final parameter is the velocity of the projectile at the time it hit.

# Events
### *[ActiveCast][8], [Vector3][2], [Vector3][2], number, [Vector3][2], [BasePart][3]* LengthChanged
###### In order, the parameters are named: casterThatFired, lastPoint, rayDir, displacement, segmentVelocity, cosmeticBulletObject
This event fires every time any ray fired by this Caster updates and moves. The lastPoint parameter is point the ray was at before it was moved. rayDir represents the direction of movement, and displacement represents how far it moved in that direction. To calculate the current point, use lastPoint + (rayDir * displacement). segmentVelocity represents the velocity of the bullet at the time this event fired. cosmeticBulletObject is a reference to the cosmetic bullet passed into the Fire method (or nil if no such object was passed in)

### *[ActiveCast][8], [RaycastResult][11], [Vector3][2], [Instance][5]* RayHit
###### In order, the parameters are named: casterThatFired, result, segmentVelocity, cosmeticBulletObject
This event fires when any ray fired by this Caster runs into something and is terminated. The first parameter references the ActiveCast that fired this event. The returned RaycastResult is the result of the ray that caused this hit to occur. segmentVelocity is the velocity of the bullet at the time of the hit, and cosmeticBulletObject is a reference to the passed in cosmetic bullet. This will not fire if the ray hits nothing and instead reaches its maximum distance.

### *[ActiveCast][8], [RaycastResult][11], [Vector3][2], [Instance][5]* RayPierced
###### In order, the parameters are named: casterThatFired, result, segmentVelocity, cosmeticBulletObject
This functions absolutely identically to RayHit with the exception that it instead fires when the ray pierces something. This will never fire if canPierceFunction is nil.

### *[ActiveCast][8]* CastTerminating
###### In order, the parameters are named: casterThatFired
This event fires while a ray is terminating (so *after* RayHit has fired, if applicable, but *before* all of the data in the ActiveCast is disposed of, which means that it *is* still safe to access cast information in this event.)

This will always fire after RayHit, if the ray hits something. If the ray reaches its maximum distance without hitting anything, then only this event will fire.

[1]:https://github.com/XanTheDragon/FastCastAPIDocs/wiki/Custom-Classes#rbxluascriptsignal
[2]:https://developer.roblox.com/api-reference/datatype/Vector3
[3]:https://developer.roblox.com/api-reference/class/BasePart
[4]:https://developer.roblox.com/api-reference/function/Workspace/FindPartOnRay
[5]:https://developer.roblox.com/api-reference/class/Instance
[6]:https://developer.roblox.com/api-reference/enum/Material
[7]:https://developer.roblox.com/en-us/articles/Function
[8]:https://github.com/XanTheDragon/FastCastAPIDocs/wiki/API-V2-Reference:-ActiveCast
[9]:https://developer.roblox.com/api-reference/class/WorldRoot
[10]:https://developer.roblox.com/en-us/api-reference/datatype/RaycastParams
[11]:https://developer.roblox.com/en-us/api-reference/datatype/RaycastResult
[12]:https://github.com/XanTheDragon/FastCastAPIDocs/wiki/API-Reference:-Function
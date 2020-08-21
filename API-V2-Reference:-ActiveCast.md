# ActiveCast

An ActiveCast represents a bullet fired by a parent [Caster][1]. It contains methods of accessing the physics data of this specific bullet at any given time, as well as methods to alter its trajectory during runtime.

# Properties

### [Caster][1] Caster
A reference to the [Caster][1] that created this ActiveCast from its Fire method.

### [CasterStateInfo][4] StateInfo
A container storing information about the caster's state.

### [CasterRayInfo][5] RayInfo
A container storing information pertaining to actual raycasting.

# Events
###### n.b. Yes, these are almost the same as that of Caster. Caster fires for *all* ActiveCasts, whereas these events are specialized.

### *[Vector3][2], [Vector3][2], number, [Vector3][2] [BasePart][5]* CastLengthChanged
###### In order, the five parameters are named: lastPoint, rayDir, displacement, segmentVelocity, cosmeticBulletObject

This event fires every time this ActiveCast updates. The `lastPoint` parameter is point the ray was at before it was moved. `rayDir` represents the direction of movement, and `displacement` represents how far it moved in that direction. To calculate the *current* point, use `lastPoint + (rayDir * displacement)`. `segmentVelocity` represents the velocity of the bullet at the time this event fired. `cosmeticBulletObject` is a reference to the cosmetic bullet passed into the Fire method (or nil if no such object was passed in)


### *[RaycastResult][11], [Vector3][2], [Instance][5]* CastRayHit
###### In order, the five parameters are named: result, segmentVelocity, cosmeticBulletObject

This event fires when when this ActiveCast runs into something and is terminated The first parameter references the [ActiveCast][8] that fired this event. The returned [RaycastResult][11] is the result of the ray that caused this hit to occur. `segmentVelocity` is the velocity of the bullet at the time of the hit, and `cosmeticBulletObject` is a reference to the passed in cosmetic bullet.


### *[RaycastResult][11], [Vector3][2], [Instance][3]* CastRayPierced
###### In order, the five parameters are named: result, segmentVelocity, cosmeticBulletObject

This functions absolutely identically to RayHit with the exception that it instead fires when the ray pierces something. This will never fire if `canPierceFunction` is `nil`.

### *void* Terminated
Fired when this ActiveCast is terminated and its Live property is set to false.

[1]:https://github.com/XanTheDragon/FastCastAPIDocs/wiki/API-V2-Reference:-Caster
[2]:https://developer.roblox.com/api-reference/datatype/Vector3
[3]:https://github.com/XanTheDragon/FastCastAPIDocs/wiki/Custom-Classes#rbxluascriptsignal
[4]:https://github.com/XanTheDragon/FastCastAPIDocs/wiki/Custom-Classes#caststateinfo
[5]:https://github.com/XanTheDragon/FastCastAPIDocs/wiki/Custom-Classes#castrayinfo
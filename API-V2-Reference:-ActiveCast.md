# ActiveCast

An ActiveCast represents a bullet fired by a parent [Caster][1]. It contains methods of accessing the physics data of this specific bullet at any given time, as well as methods to alter its trajectory during runtime.

# Properties

### [Caster][1] Caster
A reference to the [Caster][1] that created this ActiveCast from its Fire method.

### [CastStateInfo][4] StateInfo
A container storing information about the caster's state.

### [CastRayInfo][5] RayInfo
A container storing information pertaining to actual raycasting.

### table UserData
A table where the user can store arbitrary information pertaining to this ActiveCast.

# Methods

### void Update(*number* deltaTime)
Update this cast, stating that `deltaTime` seconds has passed. This should not be called by the user.

### *void* SetVelocity(*[Vector3][2]* velocity)
Sets the velocity of this cast at this point in time to `velocity`.

### *void* SetAcceleration(*[Vector3][2]* acceleration)
Sets the acceleration of this cast at this point in time to `acceleration`.

### *void* SetPosition(*[Vector3][2]* position)
Sets the position of this cast at this point in time to `position`.

### *[Vector3][2]* GetVelocity()
Returns the velocity of the cast at this point in time.

### *[Vector3][2]* GetAcceleration()
Returns the acceleration of the cast at this point in time.

### *[Vector3][2]* GetPosition()
Returns the position of the cast at this point in time.

### *void* AddVelocity(*[Vector3][2]* velocity)
Adds `velocity` onto the current velocity of the cast.

### *void* AddAcceleration(*[Vector3][2]* acceleration)
Adds `acceleration` onto the current acceleration of the cast.

### *void* AddPosition(*[Vector3][2]* position)
Adds `position` onto the current position of the cast.

### *void* Pause()
Pause this ActiveCast, preventing it from simulating. This is identical to setting Paused = true in `StateInfo`.

### *void* Resume()
Resume this ActiveCast, causing it to simulate again. This is identical to setting Paused = false in `StateInfo`.

### *void* Terminate()
Terminate this ActiveCast, setting Live = false. Fires the `Terminated` event.

# Events
###### n.b. Yes, these are almost the same as that of Caster. Caster fires for *all* ActiveCasts, whereas these events are specialized.

### *ActiveCast, [Vector3][2], [Vector3][2], number, [Vector3][2], [BasePart][5]* LengthChanged
###### In order, the five parameters are named: castThatFired, lastPoint, rayDir, displacement, segmentVelocity, cosmeticBulletObject

This event fires every time this ActiveCast updates. The `lastPoint` parameter is point the ray was at before it was moved. `rayDir` represents the direction of movement, and `displacement` represents how far it moved in that direction. To calculate the *current* point, use `lastPoint + (rayDir * displacement)`. `segmentVelocity` represents the velocity of the bullet at the time this event fired. `cosmeticBulletObject` is a reference to the cosmetic bullet passed into the Fire method (or nil if no such object was passed in)


### *ActiveCast, [RaycastResult][6], [Vector3][2], [Instance][5]* RayHit
###### In order, the five parameters are named: castThatFired, result, segmentVelocity, cosmeticBulletObject

This event fires when when this ActiveCast runs into something and is terminated The first parameter references the [ActiveCast][8] that fired this event. The returned [RaycastResult][11] is the result of the ray that caused this hit to occur. `segmentVelocity` is the velocity of the bullet at the time of the hit, and `cosmeticBulletObject` is a reference to the passed in cosmetic bullet.


### *ActiveCast, [RaycastResult][6], [Vector3][2], [Instance][3]* RayPierced
###### In order, the five parameters are named: castThatFired, result, segmentVelocity, cosmeticBulletObject

This functions absolutely identically to RayHit with the exception that it instead fires when the ray pierces something. This will never fire if `canPierceFunction` is `nil`.

### *void* Terminated
Fired when this ActiveCast is terminated and its Live property is set to false.

[1]:https://github.com/XanTheDragon/FastCastAPIDocs/wiki/API-V2-Reference:-Caster
[2]:https://developer.roblox.com/api-reference/datatype/Vector3
[3]:https://github.com/XanTheDragon/FastCastAPIDocs/wiki/Custom-Classes#rbxluascriptsignal
[4]:https://github.com/XanTheDragon/FastCastAPIDocs/wiki/Custom-Classes#caststateinfo
[5]:https://github.com/XanTheDragon/FastCastAPIDocs/wiki/Custom-Classes#castrayinfo
[6]:https://developer.roblox.com/en-us/api-reference/datatype/RaycastResult
# Caster (WIP)
A caster is an object that represents a type of ranged weapon (or whatever the module is representing). It provides a means of firing projectiles.

# Methods
### void Fire ([Vector3][2] *origin*, [Vector3][2] *directionWithMagnitude*, Variant<Vector3, number> *velocity*, [[BasePart][3] *cosmeticBulletObject* = nil], [[Instance][5] *ignoreDescendantsInstance* = nil], [boolean *ignoreWater* = false], [[Vector3][2] *bulletAcceleration* = Vector3.new()], [[Function][7]<boolean, [BasePart][3], [Vector3][2], [Vector3][2], [Material][6]> *canPierceFunction* = nil])

#### The primary projectile firing function. This has a lot of information to take in. The necessary parameters are the first three:
1. *origin* represents the origin of the projectile, or where it starts.
2. *directionWithMagnitude* represents the direction the projectile will be flying in. The magnitude of this vector should be the maximum distance this bullet is allowed to fly. This is similar to a raycast.
3. *velocity* represents the movement of the projectile. It can either be a number or a Vector3. If it is a number, it means to move in the same direction as *directionWithMagnitude* at the given speed. If it is a Vector3, the velocity of the projectile is set in world space.

#### This function also takes in several other pieces of information:
1. *cosmeticBulletObject* is an optional parameter that is basically an object to keep track of. This object is passed into the LengthChanged event. Hence the name of the variable, this is intended to be a part that is CFramed to grant a visual representation of the projectile.
2. *ignoreDescendantsInstance* is handled identically to rays in Roblox, where any BaseParts that are descendants of this object are ignored by the ray.
3. *ignoreWater* will cause the projectile to ignore terrain water and pass through it without registering a hit.

#### Finally, the function takes in two extra values:
1. *bulletAcceleration* defines a force that is applied to the individual bullet.
2. *canPierceFunction* is a function that **returns a boolean** and takes in **BasePart, Vector3, Vector3, Material** as its arguments. This function is called whenever the ray hits something (the four arguments being identical to the arguments that `RayHit` is fired with). It should return true if the bullet should ignore this hit and pierce the object, and false if the bullet should stop and register a hit.




[1]:https://github.com/XanTheDragon/FastCastAPIDocs/wiki/Custom-Classes#rbxluascriptsignal
[2]:https://developer.roblox.com/api-reference/datatype/Vector3
[3]:https://developer.roblox.com/api-reference/class/BasePart
[4]:https://developer.roblox.com/api-reference/function/Workspace/FindPartOnRay
[5]:https://developer.roblox.com/api-reference/class/Instance
[6]:https://developer.roblox.com/api-reference/enum/Material
[7]:https://developer.roblox.com/en-us/articles/Function
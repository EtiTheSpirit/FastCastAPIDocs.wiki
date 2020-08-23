# Caster
A caster is an object that represents a type of ranged weapon (or whatever the module is representing). It provides a means of firing projectiles as well as keeping track of these projectiles. It is analogous to a gun or other firing mechanism.

# Properties
### *[WorldRoot][9]* WorldRoot
The target [WorldRoot][9] that this Caster runs in by default. Its default value is `workspace`.

# Methods
### *[ActiveCast][8]* Fire(*[Vector3][2]* origin, *Variant<[Vector3][2], number>* velocity, *[Vector3][2]* acceleration, *[Vector3][2]* directionWithMagnitude, *[Instance][5]* cosmeticBulletObject, *[RaycastParams][10]* raycastParams, *Function<boolean, [ActiveCast][8], [RaycastResult][11], [Vector3][2]>* canPierceFunction)

Fires a ray from this Caster. This actively simulated ray ("bullet") is represented as an object referred to as an [ActiveCast][8]. The velocity parameter can either be a number or a [Vector3][2]. If it is a number, it will be in the same direction as `directionWithMagnitude`. Acceleration determines a constant force that is applied to the bullet as it flies. `directionWithMagnitude` represents the direction the bullet will travel (if `velocity` was a number) as well as the maximum distance it can travel.

Most importantly, `canPierceFunction` is a function that takes in the following arguments: 
- Its argument types are: [ActiveCast][8], [RaycastResult][11], [Vector3][2]
- It must return a boolean (true or false).

This first parameter is a reference to the [ActiveCast][8] that fired the function, since this function may be used across many different instances. The second parameter is the result of the latest ray hit that should be checked, and the final parameter is the velocity of the projectile at the time it hit.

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
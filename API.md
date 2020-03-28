# THIS PAGE IS OUTDATED. It is here for legacy purposes!
## Go here for the new stuff: https://github.com/XanTheDragon/FastCastAPIDocs/wiki/API-Reference:-FastCast

[1]:https://github.com/XanTheDragon/FastCastAPIDocs/wiki/Custom-Classes#rbxluascriptsignal
[2]:https://developer.roblox.com/api-reference/datatype/Vector3
[3]:https://developer.roblox.com/api-reference/class/BasePart
[4]:https://developer.roblox.com/api-reference/function/Workspace/FindPartOnRay
[5]:https://developer.roblox.com/api-reference/class/Instance
[6]:https://developer.roblox.com/api-reference/enum/Material
[7]:https://developer.roblox.com/en-us/articles/Function

# Version 9.0.0
***
## Functions
#### **void** Fire ([Vector3][2] _origin_, [Vector3][2] _directionWithMagnitude_, Variant<number, [Vector3][2]> _velocity_, [BasePart][3] _cosmeticBulletObject_ = nil, [Instance][5] _ignoreDescendantsInstance_ = nil, boolean _ignoreWater_ = false, [Vector3][2] _bulletAcceleration_ = Vector3.new(), [Function][7]<boolean, [BasePart][3], [Vector3][2], [Vector3][2], [Material][6]> canPierceFunction)

Fires a cast starting at _origin_ in the direction of _directionWithMagnitude_ with the specified _velocity_ (a number moves it in the same direction of _directionWithMagnitude_ with the given value serving as speed, whereas a [Vector3][2] is velocity in world space). _cosmeticBulletObject_ can be optionally specified to create a bullet object that is always ignored no matter what. If specified, any instance that is a descendant of _ignoreDescendantsInstance_ will be ignored by the ray. If true, _ignoreWater_ will cause the ray to ignore terrain water. If specified, _bulletAcceleration_ will be a constant force applied to the cast. Use this for wind or gravity. If specified, _canPierceFunction_ is a function that takes in parameters identical to the RayHit event (minus the CosmeticBulletObject parameter) and should return a boolean where `true` equates to *"YES, the current cast CAN pierce the hit part."* and `false` equates to *"NO, the current cast CAN NOT pierce the hit part."*

#### **void** FireWithWhitelist ([Vector3][2] _origin_, [Vector3][2] _directionWithMagnitude_, Variant<number, [Vector3][2]> _velocity_, table _whitelist_, [BasePart][3] _cosmeticBulletObject_ = nil, boolean _ignoreWater_ = false, [Vector3][2] _bulletAcceleration_ = Vector3.new(), [Function][7]<boolean, [BasePart][3], [Vector3][2], [Vector3][2], [Material][6]> canPierceFunction)

Identical to _Fire_ with the exception of _ignoreDescendantsInstance_ being exchanged for a _whitelist_ table. Only the [BasePart][3]s in this table will be hit by the ray. Everything else will be ignored. _cosmeticBulletObject_ will never be hit, even if it's in the whitelist. If true, _ignoreWater_ will cause the ray to ignore terrain water. 

#### **void** FireWithBlacklist ([Vector3][2] _origin_, [Vector3][2] _directionWithMagnitude_, Variant<number, [Vector3][2]> _velocity_, table _blacklist_, [BasePart][3] _cosmeticBulletObject_ = nil, boolean _ignoreWater_ = false, [Vector3][2] _bulletAcceleration_ = Vector3.new(), [Function][7]<boolean, [BasePart][3], [Vector3][2], [Vector3][2], [Material][6]> canPierceFunction)

Identical to _FireWithWhitelist_, except the whitelist has been replaced with a blacklist -- The [BasePart][3]s that are specified in _blacklist_ will be ignored by the ray, whereas everything else can be hit. _cosmeticBulletObject_ will never be hit, even if it's not in the blacklist. If true, _ignoreWater_ will cause the ray to ignore terrain water. 

***
## Events

#### **[RBXLuaScriptSignal][1]** RayHit([BasePart][3] hitPart, [Vector3][2] hitPosition, [Vector3][2] normalOfHit, [Material][6] materialHit, [BasePart][3] cosmeticBulletObject)

_Fires when the ray hits something. This is identical to the data returned (not the input parameters) of the [FindPartOnRay][4] method for the first four values. The `CosmeticBulletObject` parameter will be identical to the parameter passed into one of the three Fire methods._

#### **[RBXLuaScriptSignal][1]** LengthChanged([Vector3][2] originOfCast, [Vector3][2] originOfSegment, [Vector3][2] directionOfSegment, number lengthOfSegment, [BasePart][3] cosmeticBulletObject)

_Fires every time the ray is updated (a new cast is made). The OriginOfCast value is the origin of the entire cast, which will be identical to that of the origin passed into the `:Fire()` method. OriginOfSegment is self-explanatory (origin of the current segment). The DirectionOfSegment is the direction of the segment. The LengthOfSegment value is how long that segment is. The `CosmeticBulletObject` parameter will be identical to the parameter passed into one of the three Fire methods._

***
***
# Version 8.1.0
***
## Functions
#### **void** Fire ([Vector3][2] _origin_, [Vector3][2] _directionWithMagnitude_, Variant<number, [Vector3][2]> _velocity_, [BasePart][3] _cosmeticBulletObject_ = nil, [Instance][5] _ignoreDescendantsInstance_ = nil, boolean _ignoreWater_ = false, [Vector3][2] _bulletAcceleration_ = Vector3.new())

Fires a cast starting at _origin_ in the direction of _directionWithMagnitude_ with the specified _velocity_ (a number moves it in the same direction of _directionWithMagnitude_ with the given value serving as speed, whereas a [Vector3][2] is velocity in world space). _cosmeticBulletObject_ can be optionally specified to create a bullet object that is always ignored no matter what. If specified, any instance that is a descendant of _ignoreDescendantsInstance_ will be ignored by the ray. If true, _ignoreWater_ will cause the ray to ignore terrain water. If specified, _bulletAcceleration_ will be a constant force applied to the cast. Use this for wind or gravity.

#### **void** FireWithWhitelist ([Vector3][2] _origin_, [Vector3][2] _directionWithMagnitude_, Variant<number, [Vector3][2]> _velocity_, table _whitelist_, [BasePart][3] _cosmeticBulletObject_ = nil, boolean _ignoreWater_ = false, [Vector3][2] _bulletAcceleration_ = Vector3.new())

Identical to _Fire_ with the exception of _ignoreDescendantsInstance_ being exchanged for a _whitelist_ table. Only the [BasePart][3]s in this table will be hit by the ray. Everything else will be ignored. _cosmeticBulletObject_ will never be hit, even if it's in the whitelist. If true, _ignoreWater_ will cause the ray to ignore terrain water. 

#### **void** FireWithBlacklist ([Vector3][2] _origin_, [Vector3][2] _directionWithMagnitude_, Variant<number, [Vector3][2]> _velocity_, table _blacklist_, [BasePart][3] _cosmeticBulletObject_ = nil, boolean _ignoreWater_ = false, [Vector3][2] _bulletAcceleration_ = Vector3.new())

Identical to _FireWithWhitelist_, except the whitelist has been replaced with a blacklist -- The [BasePart][3]s that are specified in _blacklist_ will be ignored by the ray, whereas everything else can be hit. _cosmeticBulletObject_ will never be hit, even if it's not in the blacklist. If true, _ignoreWater_ will cause the ray to ignore terrain water. 

***
## Events

#### **[RBXLuaScriptSignal][1]** RayHit([BasePart][3] hitPart, [Vector3][2] hitPosition, [Vector3][2] normalOfHit, [Material][6] materialHit, [BasePart][3] cosmeticBulletObject)

_Fires when the ray hits something. This is identical to the data returned (not the input parameters) of the [FindPartOnRay][4] method for the first four values. The `CosmeticBulletObject` parameter will be identical to the parameter passed into one of the three Fire methods._

#### **[RBXLuaScriptSignal][1]** LengthChanged([Vector3][2] originOfCast, [Vector3][2] originOfSegment, [Vector3][2] directionOfSegment, number lengthOfSegment, [BasePart][3] cosmeticBulletObject)

_Fires every time the ray is updated (a new cast is made). The OriginOfCast value is the origin of the entire cast, which will be identical to that of the origin passed into the `:Fire()` method. OriginOfSegment is self-explanatory (origin of the current segment). The DirectionOfSegment is the direction of the segment. The LengthOfSegment value is how long that segment is. The `CosmeticBulletObject` parameter will be identical to the parameter passed into one of the three Fire methods._
***
***


# Version 8.0.0 // FastCast Redux Release
***
## Functions
#### **void** Fire ([Vector3][2] _origin_, [Vector3][2] _directionWithMagnitude_, Variant<number, [Vector3][2]> _velocity_, [BasePart][3] _cosmeticBulletObject_ = nil, [Instance][5] _ignoreDescendantsInstance_ = nil, [Vector3][2] _bulletAcceleration_ = Vector3.new())

Fires a cast starting at _origin_ in the direction of _directionWithMagnitude_ with the specified _velocity_ (a number moves it in the same direction of _directionWithMagnitude_ with the given value serving as speed, whereas a [Vector3][2] is velocity in world space). _cosmeticBulletObject_ can be optionally specified to create a bullet object that is always ignored no matter what. If specified, any instance that is a descendant of _ignoreDescendantsInstance_ will be ignored by the ray. If specified, _bulletAcceleration_ will be a constant force applied to the cast. Use this for wind or gravity.

#### **void** FireWithWhitelist ([Vector3][2] _origin_, [Vector3][2] _directionWithMagnitude_, Variant<number, [Vector3][2]> _velocity_, table _whitelist_, [BasePart][3] _cosmeticBulletObject_ = nil, [Vector3][2] _bulletAcceleration_ = Vector3.new())

Identical to _Fire_ with the exception of _ignoreDescendantsInstance_ being exchanged for a _whitelist_ table. Only the [BasePart][3]s in this table will be hit by the ray. Everything else will be ignored. _cosmeticBulletObject_ will never be hit, even if it's in the whitelist.

#### **void** FireWithBlacklist ([Vector3][2] _origin_, [Vector3][2] _directionWithMagnitude_, Variant<number, [Vector3][2]> _velocity_, table _blacklist_, [BasePart][3] _cosmeticBulletObject_ = nil, [Vector3][2] _bulletAcceleration_ = Vector3.new())

Identical to _FireWithWhitelist_, except the whitelist has been replaced with a blacklist -- The [BasePart][3]s that are specified in _blacklist_ will be ignored by the ray, whereas everything else can be hit. _cosmeticBulletObject_ will never be hit, even if it's not in the blacklist.

***
## Events

#### **[RBXLuaScriptSignal][1]** RayHit([BasePart][3] hitPart, [Vector3][2] hitPosition, [Vector3][2] normalOfHit, [Material][6] materialHit, [BasePart][3] cosmeticBulletObject)

_Fires when the ray hits something. This is identical to the data returned (not the input parameters) of the [FindPartOnRay][4] method for the first four values. The `CosmeticBulletObject` parameter will be identical to the parameter passed into one of the three Fire methods._

#### **[RBXLuaScriptSignal][1]** LengthChanged([Vector3][2] originOfCast, [Vector3][2] originOfSegment, [Vector3][2] directionOfSegment, number lengthOfSegment, [BasePart][3] cosmeticBulletObject)

_Fires every time the ray is updated (a new cast is made). The OriginOfCast value is the origin of the entire cast, which will be identical to that of the origin passed into the `:Fire()` method. OriginOfSegment is self-explanatory (origin of the current segment). The DirectionOfSegment is the direction of the segment. The LengthOfSegment value is how long that segment is. The `CosmeticBulletObject` parameter will be identical to the parameter passed into one of the three Fire methods._
***
***

# Version 7.0.0
***
## Properties

#### **[Instance][5]** IgnoreDescendantsInstance

_This property functions identically to the IgnoreDescendantsInstance parameter of Roblox's [FindPartOnRay][4] method. Any [BasePart][3]s within this instance will be ignored by the ray. __This value is not used in the FireWithWhitelist and FireWithBlacklist methods.___


#### **float** Gravity

_This value defines how much gravity the projectile is affected by in studs/sec^2. The default value is 0, meaning there will be no gravity._


#### **[Vector3][2]** ExtraForce

_This property will apply force to the ray in world space. This is good for things like wind or other factors that may determine some inaccuracy. Please see `Fire` if you need to specify force per-cast._

###### N.b. Changing this value while any cast is actively running will cause adverse effects. The cast will instantly snap over to a different location based on the new value as if the bullet was always experiencing the specified force, *not* change its curvature mid-flight.

#### **boolean** HasPhysics _[readonly]_

_This property will be set to true if the ray needs to use physics-based movement. Please see [the Information page](https://github.com/XanTheDragon/FastCastAPIDocs/wiki/Information) for information involving physics._

***
## Functions 

#### **void** Fire ([Vector3][2] _Origin_, [Vector3][2] _DirectionWithMagnitude_, Variant<number, [Vector3][2]> _Velocity_, [BasePart][3] _CosmeticBulletObject_ = nil, [Vector3][2] _BulletAcceleration_ = Vector3.new())

_Fires a ray at _Origin_ in the direction of _DirectionWithMagnitude_, allowing the ray to travel only as far as the Magnitude of the _DirectionWithMagnitude_ value. The ray will travel at (_Velocity_) studs per second if it is specified as a number. If _Velocity_ is specified as a Vector3, the bullet will use the specified velocity (In physics cases, this is the initial velocity of the bullet). If _CosmeticBulletObject_ is specified, this part will be treated like a bullet intended explicitly for cosmetic purposes. No matter what, the ray will not hit or interact with this part. If _BulletAcceleration_ is specified, the specific bullet that the caster is firing will have the force applied to it. This is an alternative to using ExtraForce should you need to have different acceleration between bullets._

###### N.b. it is possible for HasPhysics to return false even if you specify acceleration for a cast. HasPhysics is still exclusively set to true if `Gravity` or `ExtraForce` have been set to non-zero values.

#### **void** FireWithWhitelist ([Vector3][2] _Origin_, [Vector3][2] _DirectionWithMagnitude_, Variant<number, [Vector3][2]> _Velocity_, table List, [BasePart][3] _CosmeticBulletObject_ = nil, [Vector3][2] _BulletAcceleration_ = Vector3.new())

_Functions identically to **Fire** but will take in a whitelist table under its _List_ argument. Only [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart)s within this table will be hit by the ray. Everything else is excluded. If _CosmeticBulletObject_ is specified, it - similarly to the normal fire method - will be ignored in all cases, even if it's whitelisted._

#### **void** FireWithBlacklist ([Vector3][2] _Origin_, [Vector3][2] _DirectionWithMagnitude_, Variant<number, [Vector3][2]> _Velocity_, table List, [BasePart][3] _CosmeticBulletObject_ = nil, [Vector3][2] _BulletAcceleration_ = Vector3.new())

_Functions identically to **Fire** but will take in a blacklist table under its _List_ argument. All [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart)s listed within this table will be ignored by the ray, allowing casts to fire through them._

***
## Events

#### **[RBXLuaScriptSignal][1]** RayHit( [BasePart][3] HitPart, [Vector3][2] HitPosition, [Vector3][2] NormalOfHit, [Material][6] MaterialHit, [BasePart][3] CosmeticBulletObject )

_Fires when the ray hits something. This is identical to the data returned (not the input parameters) of the [FindPartOnRay][4] method for the first four values. The `CosmeticBulletObject` parameter will be identical to the parameter passed into one of the three Fire methods._

#### **[RBXLuaScriptSignal][1]** LengthChanged( [Vector3][2] OriginOfCast, [Vector3][2] OriginOfSegment, [Vector3][2] DirectionOfSegment, number LengthOfSegment, [BasePart][3] CosmeticBulletObject )

_Fires every time the ray is updated (a new cast is made). The OriginOfCast value is the origin of the entire cast, which will be identical to that of the origin passed into the `:Fire()` method. OriginOfSegment is self-explanatory (origin of the current segment). The DirectionOfSegment is the direction of the segment. The LengthOfSegment value is how long that segment is. The `CosmeticBulletObject` parameter will be identical to the parameter passed into one of the three Fire methods._
***
***

# Version 6.0.13
***
## Properties

#### **[Instance][5]** IgnoreDescendantsInstance

_This property functions identically to the IgnoreDescendantsInstance parameter of Roblox's [FindPartOnRay][4] method. Any [BasePart][3]s within this instance will be ignored by the ray. __This value is not used in the FireWithWhitelist and FireWithBlacklist methods.___


#### **float** Gravity

_This value defines how much gravity the projectile is affected by in studs/sec^2. The default value is 0, meaning there will be no gravity._


#### **[Vector3][2]** ExtraForce

_This property will apply force to the ray in world space. This is good for things like wind or other factors that may determine some inaccuracy._

#### **boolean** HasPhysics _[readonly]_

_This property will be set to true if the ray needs to use physics-based movement. Please see [the Information page](https://github.com/XanTheDragon/FastCastAPIDocs/wiki/Information) for information involving physics._

***
## Functions 

#### **void** Fire ([Vector3][2] _Origin_, [Vector3][2] _DirectionWithMagnitude_, Variant<number, [Vector3][2]> _Velocity_, [BasePart][3] CosmeticBulletObject = nil, **[Deprecated]** boolean _NoThread_ = false)

_Fires a ray at _Origin_ in the direction of _DirectionWithMagnitude_, allowing the ray to travel only as far as the Magnitude of the _DirectionWithMagnitude_ value. The ray will travel at (_Velocity_) studs per second if it is specified as a number. If _Velocity_ is specified as a Vector3, the bullet will use the specified velocity (In physics cases, this is the initial velocity of the bullet). If _CosmeticBulletObject_ is specified, this part will be treated like a bullet intended explicitly for cosmetic purposes. No matter what, the ray will not hit or interact with this part. If _NoThread_ is set to true, this function will yield until it has finished casting (either by hitting something or exceeding its maximum distance)._

#### **void** FireWithWhitelist ([Vector3][2] _Origin_, [Vector3][2] _DirectionWithMagnitude_, Variant<number, [Vector3][2]> _Velocity_, table List, [BasePart][3] CosmeticBulletObject = nil, **[Deprecated]** boolean _NoThread_ = false)

_Functions identically to **Fire** but will take in a whitelist table under its _List_ argument. Only [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart)s within this table will be hit by the ray. Everything else is excluded. If _CosmeticBulletObject_ is specified, it - similarly to the normal fire method - will be ignored in all cases, even if it's whitelisted._

#### **void** FireWithBlacklist ([Vector3][2] _Origin_, [Vector3][2] _DirectionWithMagnitude_, Variant<number, [Vector3][2]> _Velocity_, table List, [BasePart][3] CosmeticBulletObject = nil, **[Deprecated]** boolean _NoThread_ = false)

_Functions identically to **Fire** but will take in a blacklist table under its _List_ argument. All [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart)s listed within this table will be ignored by the ray. Anything not in this table will be able to be hit, with the exception of the CosmeticBulletObject (if applicable)._

***
## Events

#### **[RBXLuaScriptSignal][1]** RayHit( [BasePart][3] HitPart, [Vector3][2] HitPosition, [Vector3][2] NormalOfHit, [Material][6] MaterialHit, [BasePart][3] CosmeticBulletObject )

_Fires when the ray hits something. This is identical to the data returned (not the input parameters) of the [FindPartOnRay][4] method for the first four values. The `CosmeticBulletObject` parameter will be identical to the parameter passed into one of the three Fire methods._

#### **[RBXLuaScriptSignal][1]** LengthChanged( [Vector3][2] OriginOfCast, [Vector3][2] OriginOfSegment, [Vector3][2] DirectionOfSegment, number LengthOfSegment, [BasePart][3] CosmeticBulletObject )

_Fires every time the ray is updated (a new cast is made). The OriginOfCast value is the origin of the entire cast, which will be identical to that of the origin passed into the `:Fire()` method. OriginOfSegment is self-explanatory (origin of the current segment). The DirectionOfSegment is the direction of the segment. The LengthOfSegment value is how long that segment is. The `CosmeticBulletObject` parameter will be identical to the parameter passed into one of the three Fire methods._
***
***

# Version 5.0.16

***
## Properties

#### **[Instance](http://wiki.roblox.com/index.php?title=API:Class/Instance)** IgnoreDescendantsInstance

_This property functions identically to the IgnoreDescendantsInstance parameter of Roblox's [FindPartOnRay](http://wiki.roblox.com/index.php?title=API:Class/Workspace/FindPartOnRay) method. Any [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart)s within this instance will be ignored by the ray. __This value is not used in the FireWithWhitelist and FireWithBlacklist methods.___


#### **float** Gravity

_This value defines how much gravity the projectile is affected by in studs/sec^2. The default value is 0, meaning there will be no gravity._


#### **[Vector3](http://wiki.roblox.com/index.php?title=API:Vector3)** ExtraForce

_This property will apply force to the ray in world space. This is good for things like wind or other factors that may determine some inaccuracy._

#### **boolean** HasPhysics _[readonly]_

_This property will be set to true if the ray needs to use physics-based movement. Please see [the Information page](https://github.com/XanTheDragon/FastCastAPIDocs/wiki/Information) for information involving physics._

***
## Functions 

#### **void** Fire ([Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) _Origin_, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) _DirectionWithMagnitude_, number _Velocity_, [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart) CosmeticBulletObject = nil, boolean _NoThread_ = false)

_Fires a ray at _Origin_ in the direction of _DirectionWithMagnitude_, allowing the ray to travel only as far as the Magnitude of the _DirectionWithMagnitude_ value. The ray will travel at (_Velocity_) studs per second. If _CosmeticBulletObject_ is specified, this part will be treated like a bullet intended explicitly for cosmetic purposes. No matter what, the ray will not hit or interact with this part. If _NoThread_ is set to true, this function will yield until it has finished casting (either by hitting something or exceeding its maximum distance)._

#### **void** FireWithWhitelist ([Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) _Origin_, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) _DirectionWithMagnitude_, number _Velocity_, table List, [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart) CosmeticBulletObject = nil, boolean _NoThread_ = false)

_Functions identically to **Fire** but will take in a whitelist table under its _List_ argument. Only [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart)s within this table will be hit by the ray. Everything else is excluded. If _CosmeticBulletObject_ is specified, it - similarly to the normal fire method - will be ignored in all cases, even if it's whitelisted._

#### **void** FireWithBlacklist ([Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) _Origin_, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) _DirectionWithMagnitude_, number _Velocity_, table List, [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart) CosmeticBulletObject = nil, boolean _NoThread_ = false)

_Functions identically to **Fire** but will take in a blacklist table under its _List_ argument. All [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart)s listed within this table will be ignored by the ray. Anything not in this table will be able to be hit, with the exception of the CosmeticBulletObject (if applicable)._

***
## Events

#### **[RBXScriptSignal](http://wiki.roblox.com/index.php?title=RBXScriptSignal)** RayHit( [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart) HitPart, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) HitPosition, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) NormalOfHit, [Material](http://wiki.roblox.com/index.php?title=API:Class/BasePart/Material) MaterialHit, [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart) CosmeticBulletObject )

_Fires when the ray hits something. This is identical to the data returned (not the input parameters) of the [FindPartOnRay](http://wiki.roblox.com/index.php?title=API:Class/Workspace/FindPartOnRay) method for the first four values. The `CosmeticBulletObject` parameter will be identical to the parameter passed into one of the three Fire methods._

#### **[RBXScriptSignal](http://wiki.roblox.com/index.php?title=RBXScriptSignal)** LengthChanged( [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) OriginOfCast, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) OriginOfSegment, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) DirectionOfSegment, number LengthOfSegment, [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart) CosmeticBulletObject )

_Fires every time the ray is updated (a new cast is made). The OriginOfCast value is the origin of the entire cast, which will be identical to that of the origin passed into the `:Fire()` method. OriginOfSegment is self-explanatory (origin of the current segment). The DirectionOfSegment is the direction of the segment. The LengthOfSegment value is how long that segment is. The `CosmeticBulletObject` parameter will be identical to the parameter passed into one of the three Fire methods._

***
***

# Version 4.0.62

***
## Properties

#### **integer** ~~RayLength~~

_This property has been removed. It will no longer do anything. It has been kept here for the V4 update so that people know._

#### **[Instance](http://wiki.roblox.com/index.php?title=API:Class/Instance)** IgnoreDescendantsInstance

_This property functions identically to the IgnoreDescendantsInstance parameter of Roblox's [FindPartOnRay](http://wiki.roblox.com/index.php?title=API:Class/Workspace/FindPartOnRay) method. Any [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart)s within this instance will be ignored by the ray. __This value is not used in the FireWithWhitelist and FireWithBlacklist methods.___


#### **float** Gravity

_This value defines how much gravity the projectile is affected by in studs/sec^2. The default value is 0, meaning there will be no gravity._


#### **[Vector3](http://wiki.roblox.com/index.php?title=API:Vector3)** ExtraForce

_This property will apply force to the ray in world space. This is good for things like wind or other factors that may determine some inaccuracy._

#### **boolean** HasPhysics _[readonly]_

_This property will be set to true if the ray needs to use physics-based movement. Please see (the Information page)[https://github.com/XanTheDragon/FastCastAPIDocs/wiki/Information] for information involving physics._

***
## Functions 

#### **void** Fire ([Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) _Origin_, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) _DirectionWithMagnitude_, number _Velocity_, boolean _NoThread_ = false)

_Fires a ray at _Origin_ in the direction of _DirectionWithMagnitude_, allowing the ray to travel only as far as the Magnitude of the _DirectionWithMagnitude_ value. The ray will travel at (_Velocity_) studs per second. If _NoThread_ is set to true, this function will yield until it has finished casting (either by hitting something or exceeding its maximum distance)._

#### **void** FireWithWhitelist ([Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) _Origin_, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) _DirectionWithMagnitude_, number _Velocity_, table List, boolean _NoThread_ = false)

_Functions identically to **Fire** but will take in a whitelist table under its _List_ argument. Only [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart)s within this table will be hit by the ray. Everything else is excluded._

#### **void** FireWithBlacklist ([Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) _Origin_, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) _DirectionWithMagnitude_, number _Velocity_, table List, boolean _NoThread_ = false)

_Functions identically to **Fire** but will take in a blacklist table under its _List_ argument. All [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart)s listed within this table will be ignored by the ray. Anything not in this table will be able to be hit._

***
## Events

#### **[RBXScriptSignal](http://wiki.roblox.com/index.php?title=RBXScriptSignal)** RayHit( [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart) HitPart, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) HitPosition, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) NormalOfHit, [Material](http://wiki.roblox.com/index.php?title=API:Class/BasePart/Material) MaterialHit )

_Fires when the ray hits something. This is identical to the data returned (not the input parameters) of the [FindPartOnRay](http://wiki.roblox.com/index.php?title=API:Class/Workspace/FindPartOnRay) method._

#### **[RBXScriptSignal](http://wiki.roblox.com/index.php?title=RBXScriptSignal)** LengthChanged( [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) OriginOfCast, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) OriginOfSegment, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) DirectionOfSegment, number LengthOfSegment )

_Fires every time the ray is updated (a new cast is made). The OriginOfCast value is the origin of the entire cast, which will be identical to that of the origin passed into the `:Fire()` method. OriginOfSegment is self-explanatory (origin of the current segment). The DirectionOfSegment is the direction of the segment. The LengthOfSegment value is how long that segment is._
# Official API Documentation for FastCast.

# Version 6.0.13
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

#### **void** Fire ([Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) _Origin_, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) _DirectionWithMagnitude_, Variant<number, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3)> _Velocity_, [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart) CosmeticBulletObject = nil, **[Deprecated]** boolean _NoThread_ = false)

_Fires a ray at _Origin_ in the direction of _DirectionWithMagnitude_, allowing the ray to travel only as far as the Magnitude of the _DirectionWithMagnitude_ value. The ray will travel at (_Velocity_) studs per second if it is specified as a number. If _Velocity_ is specified as a Vector3, the bullet will use the specified velocity (In physics cases, this is the initial velocity of the bullet). If _CosmeticBulletObject_ is specified, this part will be treated like a bullet intended explicitly for cosmetic purposes. No matter what, the ray will not hit or interact with this part. If _NoThread_ is set to true, this function will yield until it has finished casting (either by hitting something or exceeding its maximum distance)._

#### **void** FireWithWhitelist ([Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) _Origin_, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) _DirectionWithMagnitude_, Variant<number, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3)> _Velocity_, table List, [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart) CosmeticBulletObject = nil, **[Deprecated]** boolean _NoThread_ = false)

_Functions identically to **Fire** but will take in a whitelist table under its _List_ argument. Only [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart)s within this table will be hit by the ray. Everything else is excluded. If _CosmeticBulletObject_ is specified, it - similarly to the normal fire method - will be ignored in all cases, even if it's whitelisted._

#### **void** FireWithBlacklist ([Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) _Origin_, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) _DirectionWithMagnitude_, number Variant<number, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3)> _Velocity_, table List, [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart) CosmeticBulletObject = nil, **[Deprecated]** boolean _NoThread_ = false)

_Functions identically to **Fire** but will take in a blacklist table under its _List_ argument. All [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart)s listed within this table will be ignored by the ray. Anything not in this table will be able to be hit, with the exception of the CosmeticBulletObject (if applicable)._

***
## Events

#### **[RBXScriptSignal](http://wiki.roblox.com/index.php?title=RBXScriptSignal)** RayHit( [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart) HitPart, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) HitPosition, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) NormalOfHit, [Material](http://wiki.roblox.com/index.php?title=API:Class/BasePart/Material) MaterialHit, [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart) CosmeticBulletObject )

_Fires when the ray hits something. This is identical to the data returned (not the input parameters) of the [FindPartOnRay](http://wiki.roblox.com/index.php?title=API:Class/Workspace/FindPartOnRay) method for the first four values. The `CosmeticBulletObject` parameter will be identical to the parameter passed into one of the three Fire methods._

#### **[RBXScriptSignal](http://wiki.roblox.com/index.php?title=RBXScriptSignal)** LengthChanged( [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) OriginOfCast, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) OriginOfSegment, [Vector3](http://wiki.roblox.com/index.php?title=API:Vector3) DirectionOfSegment, number LengthOfSegment, [BasePart](http://wiki.roblox.com/index.php?title=API:Class/BasePart) CosmeticBulletObject )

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
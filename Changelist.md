# This document goes over the changes made in any patches.

## FastCast 6.0.13
```diff
+ Velocity Inheritance added! You can now specify the bullet's velocity as a Vector3 (where it was originally just a number). This was suggested by user "JetIagged" (https://www.roblox.com/users/898618/profile/)
* Fixed a bug with the example gun causing the bullet to shoot backwards. This was not an error with the module.
- Deprecated NoThread property. Having this set to true will cause a warning to be thrown, and it will be removed in the future.
```

***
***
## FastCast 5.1.0

```diff
+ Added conditions to methods Fire, FireWithWhitelist, and FireWithBlacklist that cause them to throw an error if run with a dot (.) instead of a colon (:) (e.g. Caster.Fire(...) instead of Caster:Fire(...))
* Changed the module model itself to not include the signal module. It is now required via ID. The signal module can be found here: https://roblox.com/library/2530470096/rbxscriptsignal
```

***
***
No prior versions have been documented.
# This document goes over the changes made in any patches. This was created at version 5.1.0

## FastCast 5.1.0

\+ Added conditions to methods `Fire`, `FireWithWhitelist`, and `FireWithBlacklist` that cause them to throw an error if run with a `.` instead of a `:` (e.g. `Caster.Fire(...)` instead of `Caster:Fire(...)`)

\* Changed the module model itself to not include the signal module. It is now required via ID. [The signal module can be found here.](https://roblox.com/library/2530470096/rbxscriptsignal)
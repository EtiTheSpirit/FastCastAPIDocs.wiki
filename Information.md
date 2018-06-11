# Key information for the functionality of FastCast.

**Version 4 of FastCast has implemented a physics system.** However, **in order to make this system accurate, the casts must be delayed by one frame** in order to have the next time value made available so that rays are accurate. **This means that your ray will be one segment behind where it should actually be.**

By default, FastCast will _not_ use physics. **This means that the one-frame delay will not be notable if physics is off.** Physics will be marked as **on** if **Gravity is not 0** or if **ExtraForce is not a zero-vector.** This means that you will only see the physics delays if you set these values to something that would change the direction of the ray in realtime.

The missed cast in physics-scenarios will not likely have much of an impact as it basically means the weapon fires one frame after the user clicks.
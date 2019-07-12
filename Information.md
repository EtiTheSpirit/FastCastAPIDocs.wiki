# Key information for the functionality of FastCast.

**Version 4 of FastCast has implemented a physics system.** However, **in order to make this system accurate, the casts must be delayed by one frame** in order to have the next time value made available so that rays are accurate. **This means that your ray will be one segment behind where it should actually be.**

By default, FastCast will _not_ use physics. **This means that the one-frame delay will not be notable if physics is off.** Physics will be marked as **on** if **Gravity is not 0** or if **ExtraForce is a non-zero vector.** This means that you will only see the physics delays if you set these values to something that would change the direction of the ray in realtime.

Unfortunately this issue cannot be fixed without sacrificing accuracy, which will have worse results than a delay. Please mind that this delay is only one Heartbeat in length, which is about 1/60th of a second. This should not pose any negative impacts for players.

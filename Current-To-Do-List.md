# Format:

Plain text signifies something that is going to be done but is not actively being worked on.

_Italicized text_ signifies something that is actively a work-in-progress.

~~Strike-through text~~ signifies something that is complete.

# Version Log

## Version 11.0.0 [Unreleased]
- New object for individual bullets to allow control over their trajectory during runtime as well as terminate / pause individual bullets.
- Pierce callback will be able to determine whether or not to terminate the cast, allowing for registering hits and piercing at the same time.
- New raycast API
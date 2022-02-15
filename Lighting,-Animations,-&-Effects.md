# Light Components
The Controllable Light Setup script allows the adjustment of a Light component based on a loco controller value (see [Controls & Indicators](https://github.com/katycat5e/DVCustomCarLoader/wiki/Car-Interiors-&-Cab-Controls#controls--indicators) for bindings). The light levels are emitted by the loco controller. The Headlights value is directly controlled by the switch, with Lights Forward and Reverse dependent on both the switch state and reverser position. Both the headlight and cab light levels are also dependent on the power level of the locomotive, in turn controlled by the master fuse in diesel engines and dynamo (needs boiler pressure) in steam engines.

# Smoke & Steam Particles
## Diesel Smoke
The SmokeEmissionSetup component allows you to add an exhaust pipe location to your diesel engine. This component **must** be placed on the prefab root so that it can find the loco controller properly, but the Emission Location can be any child transform. The "Use Big Diesel Particles" checkbox controls whether the smoke emitted will be of the DE2 or DE6 variety.

## Steam Engine Particles
The SteamEmissionSetup component allows you to smokestack and cylinder particle locations for a steam engine. Each transform property controls the start location of the associated particle type.

# Driving Animations
The DrivingAnimation component is intended primarily for controlling the driving wheels of a locomotive. There are two modes of operation that can be used with this script, transform rotation and animation clip control. The speed of both modes is controlled by the locomotive speed, with the RPMs increasing to (MaxWheelslipMultiplier * wheelslipAmount) times the base speed when the engine torque exceeds the friction force. The speed of rotation is calculated using the wheel radius property for each transform or animation clip, so it is important to match the radius of your wheel meshes as closely as possible. If you want to invert the direction of rotation/animation, supply a negative wheel radius. When using the transform rotation mode, you also specify an axis of rotation - this will almost always be XAxis (perpendicular to the forward vector of the engine).

The animation clip mode provides greater flexibility than transform rotation, as you can manipulate many more properties at once. In particular, this allows the creation of running gear animation for steam engines. However, this method comes at the cost of greater setup complexity. For information on how to create animation clips in Unity, see the [manual page](https://docs.unity3d.com/Manual/AnimationClips.html).
...
(Under Construction)
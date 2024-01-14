# Cargo leaks

Certain cargo can automatically leak fluid when a car is damaged. To add such a funcionality, just add an empty GameObject to your car named `LeakPositionsTanker`, with any number of child objects for each leak's position. Fluid will exit the hole along the positive `X` axis of your object, so rotate it accordingly.

<details>
<summary>Example leak position</summary>

![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/6031c7fa-f6ee-4ac8-ace1-c3aa91ae6a95)

</details>

***
<details>
<summary>Pre Simulator update information</summary>

# Light Components
The Controllable Light Setup script allows the adjustment of a Light component based on a loco controller value (see [Controls & Indicators](https://github.com/katycat5e/DVCustomCarLoader/wiki/Car-Interiors-&-Cab-Controls#controls--indicators) for bindings). The Controllable Light component takes a reference to one or more Light components, and each of these scripts can be placed anywhere in the car heirarchy. The light levels are emitted by the loco controller. The Headlights value is directly controlled by the switch, with Lights Forward and Reverse dependent on both the switch state and reverser position. Both the headlight and cab light levels are also dependent on the power level of the locomotive, in turn controlled by the master fuse in diesel engines and dynamo (needs boiler pressure) in steam engines.

# Smoke & Steam Particles
**Diesel Smoke:**

The SmokeEmissionSetup component allows you to add an exhaust pipe location to your diesel engine. This component **must** be placed on the prefab root so that it can find the loco controller properly, but the Emission Location can be any child transform. The "Use Big Diesel Particles" checkbox controls whether the smoke emitted will be of the DE2 or DE6 variety.

**Steam Engine Particles:**

The SteamEmissionSetup component allows you to smokestack and cylinder particle locations for a steam engine. Each transform property controls the start location of the associated particle type.

# Driving Animations
The DrivingAnimation component is intended primarily for controlling the driving wheels of a locomotive. There are two modes of operation that can be used with this script, transform rotation and animation clip control. The speed of both modes is controlled by the locomotive speed, with the RPMs increasing to (MaxWheelslipMultiplier * wheelslipAmount) times the base speed when the engine torque exceeds the friction force. The speed of rotation is calculated using the wheel radius property for each transform or animation clip, so it is important to match the radius of your wheel meshes as closely as possible. If you want to invert the direction of rotation/animation, supply a negative wheel radius. When using the transform rotation mode, you also specify an axis of rotation - this will almost always be XAxis (perpendicular to the forward vector of the engine). In order to assign transforms or animators you'll need to adjust the size of the arrays as needed; the axes, start offset, and radii arrays are set up to automatically follow the size of the transform and animator arrays.

The animation clip mode provides greater flexibility than transform rotation, as you can manipulate many more properties at once. In particular, this allows the creation of running gear animation for steam engines. However, this method comes at the cost of greater setup complexity. For more information on animations in Unity, see the [manual page](https://docs.unity3d.com/Manual/AnimationClips.html).

In order to set up the driving animation, first create a new animation clip in your car folder and name it appropriately. The animation clip is where you will add keyframes describing the changes in component properties over time (see [Animation Window Guide](https://docs.unity3d.com/Manual/AnimationEditorGuide.html) from Unity manual for clip setup). Your clip should loop over the course of 1 second (1 full revolution per second). Additionally, make sure to select the clip and under the inspector tab make sure that "Loop Time" is checked/enabled.

![Creating an Animation Clip](https://foxden.cc/static/derail_valley/CCL/driver_animation_clip.png)

The next step is to create an Animation Controller, again in the car folder (visible in menu above). After creating the controller, double click it to open the Animator view and drag in your animation clip to create a new state. Create transitions from Entry and Any State to your clip (by right clicking on them) if they don't already exist. Finally, add a new float parameter by clicking the small plus symbol in the left panel (shown by red arrow below). Name the parameter "SpeedMultiplier" (case sensitive). Select the state bubble for your animation clip and in the inspector set the speed multiplier to your new parameter.

As of 1.5.1, you can add an additional float parameter to the animation controllers called "Reverser" - this optional parameter will receive the value of the reverser from the attached locomotive in the range of -1 to 1. You can use this to control blending between a forward and reverse valve gear animation, for example.

![Setting up Animator](https://foxden.cc/static/derail_valley/CCL/driver_animator_setup.png)

Return to the scene view and drag the Animation Controller asset from the folder view into the component list for your prefab root (make sure you are editing the prefab, not object instance). This will create an Animator component with your animation controller assigned to it. If the animator isn't created by dragging, manually add an Animator component and assign the animator controller to it. Check that the other properties are set like in the image below. Finally, you can now assign this Animator to your Driving Animation Setup - remember that you might need to change the size of the animators array.

![Animator Component](https://foxden.cc/static/derail_valley/CCL/driver_animator_component.png)

# Generic Bound Animations
1.5.1 adds a new component that allows control of an animation according to any cab input or indicator value - BoundAnimationSetup. This component takes  a reference to an animator and a list of cab input types and/or indicator events to subscribe to. See the driving animation instructions for how to start setting up an animation, but in place of a SpeedMultiplier and Reverser parameter, you can add float parameters for each of the bindings that you've set. The parameters names are the same as shown in the type lists, case sensitive, but with any spaces removed. For example, the input type "Train Brake" would be connected to the float parameter "TrainBrake". Be aware that while cab input values are in the range of (-1 to 1) or (0 to 1), event/indicator bindings can have a larger range depending on the specific value being watched.

</details>
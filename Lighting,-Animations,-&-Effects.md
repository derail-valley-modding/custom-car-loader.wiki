# Cargo leaks

Certain cargo can automatically leak fluid when a car is damaged. To add such a funcionality, just add an empty GameObject to your car named `LeakPositionsTanker`, with any number of child objects for each leak's position. Fluid will exit the hole along the positive `X` axis of your object, so rotate it accordingly.

<details>
<summary>Example leak position</summary>

![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/6031c7fa-f6ee-4ac8-ace1-c3aa91ae6a95)

</details>

# Animations

## Wheels

You can animate wheels in 2 ways: using a `WheelRotationViaCode` or a `WheelRotationViaAnimation` component (both have powered and unpowered versions, depending on your use case).

### Via code

This is the easiest way. Assign the wheels to the component, their radius, and the rotation axis. You can rotate the parent transform for extra customization.

![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/3b2ad96c-1053-4e57-982f-27f49309bd08)

You can have multiple components of this type to support multiple radii (like the S282).

### Via animation

Using animation will play an animation as the wheels rotate. If powered, the animation will also be sped up during wheelslip.

To correctly setup the animation, it should do 1 full revolution per second, which should correspond to 30 frames in Unity. If your animation does not match this, Unity can correct it by setting the `Speed` parameter of the animation to `NumberOfFrames/30`. Here's an example of an animation with 50 frames:

![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/49ad0f6d-34df-419e-8927-efc4c6016d2c)

You will notice the Multiplier parameter. DV will look for a parameter names `SpeedMultiplier` to scale the animation's speed. To add it, go to the `Parameters` tab of the animator, click the  `+`, select float, and name your parameter with *exactly* the name specified.

![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/822b3aba-9220-4068-a7e6-6dcf182bc7d9)

The `Start Time Offset` parameter controls exactly that. This allows you to use the same animation setup for both sides of a locomotive's valve gear, and offsetting by either `0.25` or `0.75` will rotate the 2nd set by 90 degrees.
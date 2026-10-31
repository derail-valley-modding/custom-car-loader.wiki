# 1. Repeating with Changes

With the tender complete (for now), we can move on to the locomotive. We'll be repeating the process we did for the tender, with some slight changes. For now, get the model in. Remember to adjust its position so that the origin of the prefab matches with the origin of the tender prefab.

<img alt="27 1-locomotive" src="https://github.com/user-attachments/assets/ff7e8896-9a7d-49d4-8897-8f354a45aee2" />

Once you have the position, adjust the (rear) coupler so that the buffers almost touch. The distance between the 2 hook plates should be around 60 cm. Remember, we can always adjust it later. You can take this chance and setup the front coupler too.

A locomotive is a bit more sensitive than a tender. Thus, for the colliders, we'll prepare some additional ones that prevent players from drilling holes where they shouldn't. They are placed under a child of the item colliders named `[drilling disablers]`, and each have the `Drilling Disabler Proxy` component attached.

<img alt="27 2-drill_disablers" src="https://github.com/user-attachments/assets/beba259f-90de-451b-b013-f9e8f71862ec" />

# 2. Bogies

For the bogies, we now have a combination of a regular bogie, and a fixed wheelset. First, let's just adjust the front bogie to match our model. Ensure `BogieF` matches the pivot, and the `[axle]` objects are correctly aligned with the wheel models, or the rotation will be weird. This bogie does not have brakes, so we delete those objects. We keep the contact points this time, since we want them to pivot with the bogie. Adjust their positions to match the wheels.

<img alt="28 1-front_bogie" src="https://github.com/user-attachments/assets/9c28e52e-e2b1-40e7-99d4-ad6f183efbf6" />

For the rear bogie, I'm placing it between the middle and rear drivers. Just like with the tender, every object except the `[axle]`s was removed, and a 3rd one was added. Depending on how it behaves ingame, we could even move the front driver's axle to the front bogie. Once again, we go to the car type asset, set the wheel radius, uncheck "Use Default Wheel Rotation", and align the bogie colliders in the livery. This will however make the front collider not match the axle it is on. This is simply a matter of changing the Y position and the radius of the capsule match our front wheels.

<img walt="28 2-bogie_colliders" src="https://github.com/user-attachments/assets/04c139c2-4fd2-4979-8f76-07055c0d5988" />

> [!CAUTION]
> Ensure the wheel radius in the `CustomCarType` matches the radius of your *powered* wheels. The traction calculation relies on this value.

Now we setup the wheel rotation just like on the tender, but we leave the drivers alone for now. We need a simulation to have powered wheels, which we're not doing just yet.

# 3. Interactables and Car Stats

Before we export the locomotive, we should fill in the various settings within the type and livery assets.

Locomotives usually have slightly higher values than the default in the Physics section. Of course, this will all depend on how you want the locomotive to feel. Since this is a steam locomotive, I'll increase the rolling resistance. Only 3/5 axles have brakes, so the wheel sliding value remains the same, as the usual higher value would mean it's harder to slide. For the wheel friction, I increase a bit too for now.

For the brakes, we leave most things as is (the wizard already set them up for the usual loco). However, we change the valve type and remove the handbrake, as it is only on the tender. This means we must now delete all handbrake controls from the interactables prefab, or errors will happen ingame. Brake force multiplier is also not buffed because of the 3/5 axle issue.

Finally, the damage stats are adjusted based on the existing locomotives. Then we do the same thing for the tender.

<img alt="29 1-loco_stats" src="https://github.com/user-attachments/assets/68f4ae6a-af09-44fd-96c4-8a33bdcd900d" /> <img alt="29 2-tender_stats" src="https://github.com/user-attachments/assets/103a4d16-2491-40d1-9f10-7e88cce5ef42" />

Let's also add the tender coupling components to the prefab. Since the couplers are hidden, this will enable them to still couple automatically.

<img alt="29 3-coupling_scripts" src="https://github.com/user-attachments/assets/3d987596-8c0f-4680-b354-4b290dc19c0e" />

Once that is done, we can export and finally see the locomotive in the game!

> [!TIP]
> The CCL wiki provides all values used in the base locomotives in the [Other Resources page](https://github.com/derail-valley-modding/custom-car-loader/wiki/Other-Resources).

> [!IMPORTANT]
> The mass provided in the car type is the *empty* mass. That means it does not include water in the boiler, coal in the tender, etc. It does however include anything the game doesn't really simulate, like coolant fluid.

[`<< PREVIOUS STEP <<`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-5.-Tender-Interactables)
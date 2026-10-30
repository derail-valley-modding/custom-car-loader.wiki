# 1. Brakes

When the wizard created the template prefabs, you've probably noticed there was another one with the name `<carId>_interactables`. Opening it, you will see 3 objects:

* 1 `[brake release]`
* 2 `[brake small]`

These are dummy objects that get replaced by CCL with the brake release found on all rolling stock, and the freight wagon handbrake (yellow circle). Inside the `CarCreator` folder of your project, CCL has a few other prefabs for dummy objects corresponding to the other types of handbrake found in the base game.

First, adjust the `[brake release]` to your desired position. Since we are working on a separate prefab, you can use the scene to align it, and then apply the changes to the prefab.

<img alt="11-brake_release" src="https://github.com/user-attachments/assets/7dd5a088-734a-4607-bb58-eaafd4d4ccfc" />

### Handbrake Control

Now, the handbrake. We don't want to use the default ones, so we delete those. We'll create an object to serve as a parent for all controls we add to the tender, and copy the handbrake from the model into this prefab (just Ctrl+C -> Ctrl+V the object, which will keep the position). Delete the one in the main prefab so we don't have a duplicate.

Now, we right click the handbrake object in the hierarchy, and within the context menu we select the `Add Control` option.

<img alt="12 1-handbrake_add" src="https://github.com/user-attachments/assets/a4ad9951-3c33-4414-96be-5e644763b3f2" /> <img alt="12 2-handbrake_wizard" src="https://github.com/user-attachments/assets/8aae2426-56cd-497a-8c61-5d7dedfcba06" />

We choose a lever as that is the most appropriate control type for our needs. We keep the static interaction area, and select handbrake to get a handbrake feeder rather than a port feeder (which means the control will feed its value into the brake system). We also keep the automatic reparenting option for ease of setup.

> [!TIP]
> Automatic Reparenting will change the hierarchy in a way that keeps your control's global position, yet sets its local position to the local origin. This simplifies the control creation process as most will require the objects to be at the local origin anyways.

> [!TIP]
> You can find more information about what each of these things mean in the [Controls page](https://github.com/derail-valley-modding/custom-car-loader/wiki/Controls).

### Handbrake Interaction Area

When the wizard created the control, it created a disabled object named `IA_Handbrake`. For exporting, the object must be disabled, but we can't really see what we're doing that way, so let's enable it temporarily. You'll get a console warning but that can be safely ignore for now.

We remove the original sphere collider and add a cube. This will make it so that the general area around the handbrake can be used to interact with it in mouse mode, without too much precision.

<img alt="12 3-handbrake_ia" src="https://github.com/user-attachments/assets/33a3748c-72f1-4742-90ae-44d2c49b9061" />

Once that's done, we can disable the IA again and tweak the actual control itself.

### Handbrake Lever

Setup up the lever itself takes a bit more work than the interaction area. We'll start by adding some capsules as children of the lever object and linking them to the lever.

<img alt="12 4-handbrake_colliders" src="https://github.com/user-attachments/assets/ff3a7522-875d-4dc1-84f0-cfd61cc2c970" />

These colliders are what interacts with the world, the player can grab in VR, and the things you point your mouse at outside the interaction area.

Now we add a new child to use for actually snapping your hand to the control. Note the orientation of the object: the Y axis points towards the direction of the line. We go back to the control, add the `Line Hand Snapper Proxy` component, and link this new object to it. Adjust as necessary.

<img alt="12 5-handbrake_snapper" src="https://github.com/user-attachments/assets/16e79a04-605e-4246-bff0-826c6343b1e3" />

Now let's fill in the lever settings. This will need trial and error, as each control is different. For this one, I'll match the S282's handbrake settings, as it is very similar to it.

<img alt="12 6-handbrake_settings" src="https://github.com/user-attachments/assets/ee4ed746-b920-4bb3-b402-ed4acf5f7932" />

Note the editor visualisation section. This doesn't do anything in the game itself, but you can use it to adjust the gizmo and make setup easier. The blue line should be aligned with the model's position (and the angle limits can be set based on that). This should explain why some controls can start at 0 and others at negative (or even positive) rotations.

Now, you can add your own audio clips to the lever, but I will setup a grabber to use base game audio instead. This is often a good choice for controls, there's a large variety of clips, you don't need to record a lot of different audios, and decreases the final mod size. After adding the grabber, you can drag and drop the lever script to link it, and we'll resize the array to fit 2 clips. We don't want the notches to make sound, so we leave that one alone.

<img alt="12 7-handbrake_sound" src="https://github.com/user-attachments/assets/338aba98-864e-461b-a3e7-ed2b744488f1" />

Only one thing is missing from this being a fully fledged control, and that is keyboard inputs (and other controller types of course). Right click the control in the hierarchy (the one with the lever script), and from the context menu we'll select `Setup Control Inputs`.

<img alt="12 8-handbrake_inputs" src="https://github.com/user-attachments/assets/45bced10-19cb-444f-9f91-5a0c2e1fdeec" /> <img alt="12 9-handbrake_inputs_wizard" src="https://github.com/user-attachments/assets/b782b1cd-a6ae-4fa0-a583-f202f72e1caf" />

This will have added the necessary scripts to make the control work with keyboards, Rail Drivers, and anything else one might want.

# 2. Other Controls

A tender does not have only a handbrake (usually at least). We'll want to bring the rest of the controls into this prefab, the same way we did the handbrake.

<img alt="13-other_tender_controls" src="https://github.com/user-attachments/assets/49e22dbd-2945-40db-9b2d-5a5538296870" />

But alas, we will not set them up just yet. While the handbrake did not require a simulation, if we're to have controls that remember their positions, we need ports, which are part of a simulation. Without that, going away from the vehicle and returning would reset them to their default positions. This might be fine in some situations, so don't feel like everything needs simulation because it has controls.

# 3. First Export

At this point we already have something that can be seen in the game. In fact, besides the lack of cargo, these were around the same steps needed for a custom wagon to work. So let's head to the pack asset and export. Remove the loco from the array for a faster export (the locomotive isn't really ready yet anyways).

We'll probably get some warnings. Let's see if we can correct them.

<img alt="14 1-first_export" src="https://github.com/user-attachments/assets/dfac8f7c-7925-4eb3-969f-ab0f19b3e0a3" />

You can click on the 💡 button to open the relevant object where the warning or error is.

1. No delete prevention set

This means the tender, not being a generic car, should have something that stops it from despawning as soon as it has no purpose. We'll change the setting to be a time based car visit (when you interact with it, it resets a timer of 2h before it can despawn), and additionally the option that propagates to the front. This means the locomotive will also get its timer reset, since it is always coupled in the front of the tender.

2. No icon

Exactly what it says on the tin. If you have an icon made, you can set it, otherwise ignore this warning for now.

3. No CustomizationPlacementMeshesProxy

Our prefab lacks a critical component for the gadget system, allowing things to be attached to the tender. This is not only for functional gadgets, but also flags and other cosmetics. We'll add it to the root of the prefab, there's no need to change anything on its settings.

4. Vehicle cannot be serviced

Since we don't have a generic car, CCL will check that it can be detected by service stations, for repairs and resource refills. All we need is to add the `Service Collider` component to at least one of the colliders under `[collision]`. This means you can make the vehicle only detected if it has a specific part of it on the service station.

Once that's taken care of, we redo the export process and the warnings should've gone away. We now have a nice tender ingame!

<img alt="14 2-ingame" src="https://github.com/user-attachments/assets/e5d41ebf-b6b4-4d50-b7ab-71031fad43bb" />

And so for the next major step, we'll get a simulation on our tender.

[`<< PREVIOUS STEP <<`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-2.-Prefab-Basics) [`>> NEXT STEP >>`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-4.-Simulation-Basics)
# 1. Simulation

We can now add the simulation. Using the wizard once again, we select the most relevant.

> [!NOTE]
> If you've been making a tank engine (S060 basis), then the simulation will contain the tender components in addition to the regular ones.

You might notice that in addition to the regular sim components, the wizard added a `Magic Shovelling Proxy` to the prefab. This is what makes shovelling from the HUD work, so leave it there.

Now let's go over the sim components we have, to remove what we don't need, and add others we do need. Once again, it's better to remove the components one at a time. Since the simulation is more complex, we should check the `Sim Connection Wizard` (there's a button to open it in the connections definition) to see what might be disconnected by the removal of some components. In this example, we're getting rid of the dynamo, so we check which connections it has:

<img alt="32 1-connection" src="https://github.com/user-attachments/assets/9856415d-5a25-43c7-91b3-2a91b489064e" />

This connection will be severed once we delete the dynamo, but that calculator (which simply adds the steam consumption of all sources together) will now have an extra entry. So we'll have to go in there and remove it. You may also realise that this calculator is where you can add more steam consumption sources for either appliances or even more steam engines.

<img alt="32 2-calculator" src="https://github.com/user-attachments/assets/1d9f88c9-3c53-4444-a024-87eb2dbc3d22" />

Also note that ports are not automatically removed from the "Neutral State Setters" of the `Base Controls Override Proxy`. The validator will warn you about it just in case. I will also remove the headlight decoder as this loco does not have headlights, and the bell (similar removal process to the dynamo).

This locomotives features 2 independent injectors. We could simplify it and either make one unusable, or have both control the same port. It's a bit eh though, so let's instead use one of CCL's components that can double a control into 2 additive ones. We don't want to destroy connections the injector has however, so before deleting let's disable the automatic connection removal.

<img alt="33 3-auto_clear" src="https://github.com/user-attachments/assets/643207d9-9c6b-4f54-a0f8-5e146fcd6aa2" />

Now, we can delete the `External Control Definition Proxy` and add a `Doubled Control Definition`. Back in the connections definition, we can reenable the automatic removal. If you added it to the original object, it'll have kept the same ID as the original, so any ports that were the same still work.

You may notice that our new control now appears at the bottom of the list, and there may be a missing one where the original injector was. Since we want to preserve execution order, we could manually drag the entry to its old place, and remove the old one. CCL makes it easier with the "Auto Sort From Hierarchy" button at the top of the component, which will sort the execution order based on the order of the GameObjects themselves, and move any missing entries to the top so that they're easily visible.

At the bottom of the execution order, you may have noticed I left the 2 "lamp" components in. This is because they're not actually going to be physical lamps, they'll just be dummies for the HUD to read the lubrication status of the locomotive. This may often be the case on custom locos that don't have certain features physically, yet we should still warn the players through the HUD. Lubrication doesn't have its own indicator, so it'd be unfair to not show it in some way to comfort players.

The only thing left is adding the miscellaneous control ports, but we'll add them as needed when we get to the interactables. Let's validate the pack and see if anything is missing.

<img alt="33 4-validation" src="https://github.com/user-attachments/assets/a3f5c674-3c25-4f6c-92a8-634a92033047" />

We got 1 error that we'll take care of in the next section, and invalid connections for the injector. As it turns out, the port's name is slightly different, but we can just check in the list of connections and fix it in the dropdown. We also fix it in the neutral state setters.

<img alt="33 5-port_fix" src="https://github.com/user-attachments/assets/de3ea96f-abd2-463c-895f-aced2deadfea" />

Now, let's go over the various sim components.

# 2. Components and Stats

To finalise the core simulation of the loco, we need to give the loco it's "real stats". We'll take this chance to understand the components a bit more too.

Starting from the top, we have a bunch of controls. These mostly use the `External Control Definition Proxy`, and some of them have the `Overridable Control Proxy`. This script is used for a bunch of controls (which are shown in its dropdown), and should *always* be present for them. It's what allows the game to detect the ports for multiple things, like the HUD.

Some controls have specialised scripts, like the Reverser. In this case, it has a built-in port that converts the control range (0 - 1) to the normal "reverser range" (-1 - 1). The whistle (horn) also has a more specialised script due to being able to either rest at 0 (most locos), or at 0.5 (DE6).

For the injector, we have this `Doubled Control Definition`, which splits the full range of the control equally between 2 ports. This means the HUD shows 1 control, that can control the other 2, while physical interaction lets you work each individually.

After the controls, we have a helper component that defines a custom port. This one is used for the number of powered axles, important for traction calculations. Some locomotive types provide this value in a different way (like DEs with 1 TM per axle).

The water detector is used to know when the locomotive is underwater, which will extinguish the fire.

> [!IMPORTANT]
> The coal dump control has a default of value of 0.5, and should remain this way to work correctly. This is a limitation from how it is implemented ingame.

The firebox is our first complex object. Besides its own stats, it has a bunch of other components attached. Usually, you only need to adjust the capacity values and the burn time of coal.

* The Sim Controller connects the outside with the firebox, so that shovelling, lighters and all that works.
* The Engine On Reader tells the game which port is used to know the engine is working.
* The Power Off Control is yet another specialised overridable control, and in this case connects directly to the firebox rather than having a separate control.
* The Environment Damager allows the engine to have emissions. You can have multiple in a single locomotive.
* The Resource Mass provides the mass of the coal in the firebox so that it contributes to the locomotive's weight.

The consumption calculator is as mentioned before a simple adder, for the total steam consumed by the appliances and systems of the locomotive.

The boiler is our next complex object. Most of its values are also derived from the real locomotive.

* The Sim Controller, like the firebox one, connects the outside. In this case, it's just to get the angle of the locomotive.
* The Explosion Activation is what makes it go boom once the simulation tells it the boiler died. You don't need to change anything here, but you must add the anchor where the explosion happens.
* The Resource Mass this time provides the mass of the water in the boiler.

The compressor usually needs to changes in the steam locomotives. The Sim Controller connects the brake system to the simulation (as mentioned before, the brakes aren't part of the simulation, which allows them to exist on all rolling stock).

The lubricator is the same. The control has a smoothing component, because we're using a button. This makes the motion look smoother than going straight from stopped to full speed. You can use the same kind of setup on other things too.

The oiling points are setup in 2 parts: here we just set the settings of each oiling point, and their number. Once again, there's usually no need to change anything besides the count.

The steam engine makes up the entire steam chest and piston mechanism. Like before, you'll want to use the real life numbers here whenever possible. The steam chest includes the entire pipe system between the boiler and the pistons themselves, which might not really be a value you have, so you'll have to make some guesses in this section. The water and damage values usually do not require any changes either, but you might wish to change the condensation rate. The S060 has a lower value than the S282, meaning the cylinders build up water slower, so you have to open the cylinder cocks less when shunting.

The exhaust component controls most passive steam values. You might only need to change the passive exhaust on your locomotive.

The traction component doesn't need any setup itself, but it has a component that will *feed* the values from the outside to the simulation, similarly to the sim controllers of the firebox and boiler. It also has the Wheelslip Controller, that once again doesn't need any setup changes. Usually, the difference here stems from how different drivetrains lend themselves to different wheel RPMs.

The `tenderWater` and `tenderCoal` components are here to make the tender resources available to the locomotive. Similarly to the powered axles helper port, we use the `Configurable Ports Definition Proxy` to define ports for the values we were sending from the tender. For each consumer in the tender, we have a provider in the loco, and vice versa.

> [!NOTE]
> If you're making a tank engine, then you have the containers themselves here, without broadcast providers/consumers.

Finally, the lamps. As mentioned, they're actually for use with the HUD, rather than being real lamps, since steam locomotives usually don't have those. The default values are correct for these lamp types, so they shouldn't be changed. The one with higher warning thresholds is connected to the lubricator. The other is connected to the oiling points, and will be triggered as soon as any of them reach those thresholds.

And that covers the basic simulation parameters. This means we can now start making the actual control objects. If we need any new controls, we'll just add them as we go.

# 3. Wheel Rotation

Before that however, we will take the chance while we have the main prefab still open to add the powered wheels.

Near our wheel rotation component for the unpowered wheels, we add the `Powered Wheels Via Animation Proxy`. Here we'll link the animator controller(s) for the valve gear and wheels.

Now, let's create an empty Animator Controller asset. We open it, and add 2 float parameters: `SpeedMultiplier` (must have that name) and `Cutoff` (you can set this one to whatever). The `SpeedMultiplier` will be used to control how fast the animation plays, and `Cutoff` will be used to blend between cutoff states.

> [!NOTE]
> It is not required to do cutoff this way, but it's probably the easiest one.

For your model, you should export 3 versions of the valve gear animation: one with the cutoff set to full forwards, one set to neutral, and another set to full backwards. The animation should always be exactly 1 rotation of the wheels, always in the same direction. Back in the controller, we add a new blend tree.

<img alt="34 1-blend_tree" src="https://github.com/user-attachments/assets/0518e15d-f7f2-4153-8736-80963a27abd3" />

Set the blend tree's speed multiplier to use the `SpeedMultiplier` parameter. Open the tree itself, and set it to use the cutoff as its parameter. Then, add the 3 motions, uncheck "Automate Thresholds", and set them to go from -1 to 1.

<img alt="34 2-blend_tree_setup" src="https://github.com/user-attachments/assets/2dc4cd9d-5526-45a6-a8e1-635f932f5841" />

Back on the prefab, just like we did before, let's add an `Animator Port Reader Proxy`, and set it to use the `reverser.REVERSER` port to the change the `Cutoff` parameter.

Now, let's add the `Powered Wheels Manager Proxy` (it usually is on a separate object, but in this case we can add it to the wheel rotation as it is so simple). Next, we add the `Powered Wheel Proxy` to the `[axle]` objects in the bogies that correspond to our powered wheels, and link them here. The powered wheel scripts have a field for a transform, however we are using an animation, so they are not required to be set.

Finally, let's repeat the setup we did on the tender for the wheel sparks. We will also add a `Wheelslip Sparks Controller Proxy`, as besides the wheel *slide* effects, that happen when braking too much, we have slip, from applying too much power. Once again, move the spark anchors of the non-pivoting wheels outside the bogie objects.

And that's it, we have working valve gear animations.

# 4. Handbrake

Remember how the locomotive itself has no handbrake, only the tender? You might've noticed that the S282 still lets you change the handbrake from its own HUD. So, we'll add a `Virtual Handbrake Overrider` to the `[sim]` object, and configure it to the rear direction. We'll also add "Tender" to "Car Kinds", so that all tenders can share the handbrake when coupled.

[`<< PREVIOUS STEP <<`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-6.-Locomotive-Prefab-Basics) [`>> NEXT STEP >>`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-8.-Locomotive-Interior-and-Interactables-Prefabs)
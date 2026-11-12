# 1. HUD

As it stands, we could already export the locomotive and have a fully functional engine. However, we aren't really supporting any comfort players, and testing is also troublesome if we don't have the HUD. So let's add it.

If you've been following the tutorial correctly, you've added the loco controls/indicators/lamps readers. In truth, that was already 50% of the setup done. All we're missing now is setting up the HUD itself, and testing to see which controls need to be reversed.

### HUD Config

Let's right click the project assets and create a new "HUD Layout". We're not going to use the S282 or S060, as we have quite a few different things (like the lack of dynamo and headlights), so select "Custom" in the HUD Type dropdown.

We can use the quick setup buttons to quickly add all the steam basics. We also add the correct brake layout. Now it's just a matter of going through each section and ensuring the controls and displays we want are active.

Now, we just need to link the HUD asset in the car type, and that's done.

### Reverse Controls

For this next part, we'll need to export the locomotive and look at it ingame. First, test the controls physically, and ensure they behave the way you expect them to. If something moves the wrong way when you scroll with the mouse, you can just change the scroll amount to negative in the control's settings. Once you've adjusted all of them, we'll export again, and this time we'll scroll the controls through the HUD. If there are any scrolling the wrong way, we add that control to the "Reverse Direction List" in the Interior Controls Manager, that you've added to the interior prefab.

<img alt="41-icm" src="https://github.com/user-attachments/assets/d1483e54-9703-40f4-8d07-3d350cd44aba" />

> [!NOTE]
> If the brake cutout button is not working, it will need to be placed in the reverse list. This is a quirk of how the game implements the HUD for it behind the scenes.

Once you're satisfied, the HUD is done.

# 2. Cab

Adding a cab is simple too, as we can once again use the context menu to add a cab automatically. All we need to do is adjust the positions of the objects now.

The `[cab]` object itself is placed on the floor where teleporting with `F` should place the player. A light blue sphere will be drawn at its position.

The collider should cover all of the cab, just a bit larger to make it easier to use.

The highlight should be placed in the middle of the cab, which usually means in the same position as the collider. You can place it a bit higher to match the height of the windows if it doesn't look good ingame.

Finally, the roomscale position. This is where you're teleported in VR when using roomscale, so it should be in the exact middle of the cab's floor (matching the middle of the play area). A beige sphere will be drawn at its position.

> [!NOTE]
> You can only have 1 teleportable cab per loco.

# 3. Particles

Particles are, once again, quickly made through the context menu. You do not need to, but the context menu has decent presets for steam and diesel locomotives. For steam especially, the wizard is recommended.

Once we do, we just need to place the objects in the right places. These are all particle systems from the game, but you can use your own too.

### Particle Port Readers Controller Proxy

This is the main script controlling particles. For each group of particles, we have an entry in the "Particle Port Readers" section, which can have any number of updaters. Each updater reads a port, and can change any number of properties in the systems from its value, which gives you a lot of freedom to do all sorts of effects.

### Cylinder Cocks

These particles are the ones coming out from near the cylinders with each chuff. It's important to position them right, or else the steam will look very weird. Adjust the curves so that they match the animation of your valve gear. You can use the buttons to quickly edit them to the correct ones.

<img alt="42 1-cyl_cock_particles" src="https://github.com/user-attachments/assets/c68f79dd-514b-42fb-a4a2-f3d9da3c816f" />

The setup will make particles only for a 2 cylinder setup, but you can add more. When you have 3 cylinders, they will be offset by 120 degrees, rather than 90, which means you must edit the curves manually to match that. With 4 or more, they're all offset by 90 degrees again.

### Smoke

The smoke particles are easy, you just need to align them with the chimney. There's a second part of the setup in the main particle component, under the "Particle Color Port Readers" section. This controls the colour and density of the smoke, and is already configured for you too.

### Blowback Particles

These are the fire particles that come out from the firebox when you don't have enough airflow and forget to close the door when entering a tunnel. You should place them near the stack, in the middle of the loco. The anchor child is then moved to the firebox's opening. Keep the forward axis pointing into the firebox.

### Boiler Drip

Separately from these, we have a special particle system in the interior prefab. This one is used as something of a warning, when your boiler has too much water. So let's use the context menu again to create the "Boiler Water Drip" template.

You usually should position this one in a place above the top of the sightglass, where some water leakage may happen. If there are no suitable places, you can skip adding it, most people may not even realise this feature exists (did you?).

[`<< PREVIOUS STEP <<`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-8.-Locomotive-Interior-and-Interactables-Prefabs)
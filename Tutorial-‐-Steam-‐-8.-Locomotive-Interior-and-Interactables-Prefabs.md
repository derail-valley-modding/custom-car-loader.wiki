Besides the main prefab and the interactables, a locomotive also has an interior prefab. From a player's perspective, the latter 2 are almost the same. However, they behave in completely separate ways internally. The interactables are still active when outside the vehicle, while the interior gets deactivated as soon as the player steps out. This optimises a lot by disabling a ton of physics objects that could be active without need.

Let's start by creating a new prefab, and moving all our interior into it. Controls in the exterior and windows should all instead be moved to the external interactables.

<img alt="35 1-interior" src="https://github.com/user-attachments/assets/cad92405-c03e-4487-aff5-c7130d66f5a2" />

We'll link it in the livery too, so that it is detected and exported.

<img alt="35 2-link" src="https://github.com/user-attachments/assets/c6629579-9a99-410a-87d1-0fb9393ed622" />

Now in the main prefab, we'll instead add an empty object called `[interior LOD]`. DV will automatically detect it (and complain if you have an interior prefab but not this object), and it will be used as the anchor to spawn the interior and interactables prefabs. This usually means you should leave it at the origin of the prefab, unless all your prefabs have offsets.

Any objects under this one will be disabled when the interior prefab is loaded (you're on the locomotive), and then loaded back when you step out. Here you'll want to have the LODs for the interior of the locomotive (usually a static version of the cab and all controls at least).

# 1. Controls

Once again, let's add controls for everything. First, we start with the levers, as we already used those for the tender. There's a new component we'll be attaching to them: unlike the brakes, which will automatically (and always) display as percentages in the HUD, the rest of the controls may not do it. So we add one of the various control names components to the what we are working with: percentage for cylinder cocks, notched numbered for regulator...

Pay special attention to the following:
* The Coal Dump should not have notches, and should rotate the same amount to both sides, so that it springs back correctly.
* The Whistle should not have notches, and only rotate towards the max angle.

Now, let's setup the rotary controls. These are quite similar to levers, but are better for valve-like controls. There are not many differences, only that you might want to go with a `Valve Hand Snapper Proxy` rather than a line snapper in most cases.

There's a thing we have do do however, and that is adding an invisible, dummy control for our main injector port. The HUD requires physical control objects to exist, and since our injector is actually 2 + 1 controls, we need that dummy for it to work. To ensure there's no weird conflicts, it will have double the amount of notches of the single injectors, and we'll double the mouse scroll so it goes 2 notches at once in the HUD, as if it was the doubled versions. We also don't need an interaction area, and we can disable the collider object (but leave it referenced so the game doesn't complain). We'll want to add the keybinds to this one, rather than the 2 individual injectors.

<img alt="36 1-injector_half" src="https://github.com/user-attachments/assets/ad9389c8-43ad-46db-86a2-b0b853083c59" />
<img alt="36 2-injector_combined" src="https://github.com/user-attachments/assets/5b794668-a1bb-4aa2-86a8-397db4c114c4" />

Of course, we'll check it later to see if it works as expected.

The last control we have in the interior is the reverser, which we'll make using one of CCL's custom controls: a screw. It allows controls that go outside the -177 to 177 degree range, but can only do full revolutions. In our case, we don't want it to move back and forth either, so we set it to have no travel. Make sure the direction is correct.

Now add 2 scripts to the root of the prefab: the `Interior Controls Manager Proxy`, which will let us reverse the HUD controls, and the `Loco Controls Reader Proxy`, where we set up the control references. Remember to link the objects with the controls in them, not their parents. Any control not here is automatically assigned. We'll also turn off "Electrics Fuse Affects Indicators" in the ICM so that they work even without electricity (even if the fuses on them aren't set, this still must be disabled). As for filling the reverse list, we'll see which ones need it after we test the loco.

### External Interactables

We repeat what we've done for the external interactables prefab. Let's start with the levers and rotaries, before we head to the most finicky control type, the pullers. For outside controls, you might not need to add interaction areas, as there's usually less interference from other things to use them.

For pullers, we will need a specific control setup. First, use the wizard to setup the control as usual. Now, we'll add a new object to use as a pivot to orient our puller, and then we set it as the parent of the control. Note the orientation, with the Y-axis pointing *opposite* the intended direction of movement (yellow).

<img alt="39 1-puller_pivot" src="https://github.com/user-attachments/assets/3c3c1c3f-4f9c-4311-9258-38a909b57f5a" />

> [!TIP]
> Move the model outside the hierarchy of the control so you can easily set it up without needing to adjust it every time.

Now the control object must be set to the local origin under the pivot. No rotation either. After this, we add an anchor as a sibling to the puller. The pullers let you use an automatic anchor, but that requires the puller control to be placed at the midpoint. This anchor is just an empty object, placed at the midpoint of your puller's travel. I want it to move 45 cm (0.45), so it is placed at -0.225 (-22.5 cm). Link this anchor in puller, after selecting "Use Custom Connection Anchor". We'll also set the "Linear Limit" to this value (0.225), because it is how much the puller can move away from the anchor in each direction.

<img alt="39 2-puller_anchor" src="https://github.com/user-attachments/assets/6e0f2ab5-b12b-42c2-998a-fedc8af81d1a" />

Once that is done, we will turn on "Use Stepped Puller". When this is off, the puller will try to spring back to its original position, which is not what we want here. Now we just need to configure the other settings the same way we do the other controls, and it's done.

### Lubricator

The lubricator has some special setup. In truth, the lubricator handle is just a button, so let's go ahead and use the wizard as usual. To make it simpler, let's set our rotation to 0 on the newly created object. Now, we add the `Lubricator Ratchet Proxy` script to this so it acts as a pivot. This will let us rotate the control through the animation of the linkage from the wheels to the lubricator. Now on the button itself, we'll disable rigidbody and joints (we don't want the button to move anything after all), ensure the offset is 0, and turn on both toggle options. This will make it be active as long as we're clicking on it. Now, we add a `Rotator Port Reader Proxy` to the button, which will read the smoothed port, and will make it rotate when the button is pressed.

<img alt="40 1-lubricator" src="https://github.com/user-attachments/assets/08404294-d7d8-4f76-95f2-2283398b9cac" />

Now we go to our main prefab, and find the linkage that will power the lubricator. We'll add the `Lubricator Ratchet Driver Proxy` to it.

<img alt="40 2-ratchet_driver" src="https://github.com/user-attachments/assets/43cfa6e4-3c20-4d8e-a6b8-bca411729c9e" />

> [!IMPORTANT]
> This only detects rotations done in the local **X** axis.

I'll repeat these steps since there are 2 lubricators. Be aware however that there can only be 1 lubricator driver per loco, the others will be ignored. This means both lubricators will rotate at the same time. Since this is the same control but duplicated, it does not have the keyboard input scripts attached.

# 2. Indicators

Now let's setup the indicators. This is once again the exact same process we've used for the tender. For gauges, you'll want the gauge type, but sometimes, the gauge lagging type is more appropriate. Those times are usually things that have fast deltas (values change very quickly), since the gauge will smooth this change so it looks more natural. In our case, this will be speedometer, and the chest pressure.

You may also notice that the value type lets you select brake readers. As mentioned, with the brake system not being part of the simulation, you also need a separate component to read from it.

Another important thing to note is that gauges displaying pressure need to be calibrated to the atmospheric pressure. So the brakes or the boiler start at 0, but internally, that's actually a pressure of 1. A brake gauge gauge that goes from 0 to 8 will internally go from 1 to 9.

### Sightglasses

For the sightglasses, we'll use one of CCL's template prefabs. This lets you use a special shader that matches the ones in the S282 and S060, rather than trying to mimic water with a cylinder or other workarounds. To start, just add the sightglass prefab found in `CarCreator/Prefabs/Demos` into the interior, and unpack it. We'll get rid of the dummy model. Adjust the position and scale of the indicator object to your model, and ensure the orientation is correct, as shown in the image below. Do **not** modify the `sight_glass` object under the indicator, or it might stop looking correct.

<img alt="37 1-sightglass" src="https://github.com/user-attachments/assets/09e94d7b-aa78-4a50-a54a-562c1a4a4b64" />

Now, in the `Generate Sight Glass` script, we adjust the tiling of the background texture. Usually you want to leave X at 1 unless you have a very wide sightglass. The Y value is your indicator's Y scale divided by the X scale. This will ensure it keeps square proportions. The glass tiling doesn't need change unless, once again, the sightglass is too wide or thin. In this one, always leave the Y value at 1, and change X as needed to look good. There's no need to keep proportions here. The pipe thickness is the % of the width occupied by the pipe, the tint doesn't need changing either, and if you wish, you can replace the textures of the background and glass with your own.

As we have 2 sightglasses in this locomotive, we can just copy the setup over to the other one now. Since they're the same, we can also remove one of the generation scripts and reference both renderers in a single script, although CCL will be smart and use the same genrated material *if* the 2 scripts have the same settings. Also note I multiplied the scale by 2 to make the stripes thinner.

<img alt="37 2-sightglass_generate" src="https://github.com/user-attachments/assets/0d9b3db7-1d32-4d5c-8ff1-fde28de31980" />

We'll also make this a bit fun by making the sightglasses themselves controls. So we'll just turn the sightglasses into rotaries as usual, and set the indicator as a child. This allows us to rotate them. We can either add ports for these 2 controls, or leave them without ports, which will reset them when you reload the interior (step out and back in).

### Firebox

The firebox is a mix of control and indicator. The creation process is a bit complex so CCL provides a quick way to set one up through the context menu, so we'll do that and go through what each thing does. After adding a firebox through the wizard, set its position to match the firebox opening of the loco.

* Fire Obj and Sparks Obj: these are the particle effects for the fire and sparks. The wizard adds a component that copies the original system used by the game at runtime, but you can use your own particle systems instead. If you're using the copiers, the cyan lines show the emission direction, which should be upwards for the fire, and out of the firebox for the sparks.
* The Coal Collider isn't linked here, since all colliders under this object act the same as it, but it is where you must use the shovel to transfer coal into the firebox. It should be placed inside the firebox, and scalled to cover the opening.
* The Helper Trigger VR is a collider used to help shovelling in VR, as the shovel collision box might not work nicely with the loco's own collisions. It's placed outside the firebox, covering it.
* The Ignition Collider is the one that must be interacted with to start the fire. It is placed inside similarly to the coal collider.
* The renderers are the objects that you want to light up with the fire. This is usually the coal itself, and possibly the firebox.
  * Note that the material assigned to these renderers must have emission active (screenshot below is with full emission for show, but set it to pure black).
* The Fire Light is the light emitted from the firebox to the cab. It should be able to reach the back walls of the cab (which might be the tender).
* The Fill Light is the light inside the firebox itself.
* The Bounce Light is the light used to fake the reflection from the back wall to the front of the cab.
* The `[animation_pose_target]` is a special object that isn't linked either, but if present, will be used to place the lighter when you interact with the ignition.

<img alt="38-firebox" src="https://github.com/user-attachments/assets/3dd7aab3-2f9b-48ef-afbd-a640f0a747a2" />

Now, we'll have to add the actual indicator so that the coal works as expected. Usually a slider is good here, that moves the mesh downwards. You can also scale or rotate it to better fit your vision.

Finally, let's take a look at the `Item Use Target Proxy`. This lets us designate other colliders to act in conjunction with this object, by redirecting interactions back to this. We'll link here the collider that covers the firebox opening in the firebox door's interaction area, to make things easier to use. In that collider, we'll also add the `Item Use Redirect Proxy` and link it back to this one.

That redirection has another purpose, and that is to make some keyboard inputs work for the fire and shovelling. So in the control of the firebox door, we add the following script (in addition to the other input proxies added by the "Setup Control Inputs" wizard).

<img alt="36 3-firebox_extra" src="https://github.com/user-attachments/assets/19fef433-50eb-4df1-91d3-872f74677010" />

Since the "input" type proxies require a control, we couldn't add it directly to the firebox itself, so the redirect will do it for us.

### Dummies

Just like we did with the controls, we'll add a `Loco Indicators Reader Proxy` and link everything up. At this point, you may notice that there's quite a few indicators we don't have, and whose gauges don't really exist. So we'll create a bunch of dummy indicators (invisible gauges with an empty object as a needle) for them. Do remember some of these indicators are outside, in the interactables, so no need to make dummies for those. You can also make the fire particles move with the coal, which can improve the visuals.

For the last 3 indicators, it's a bit odd but they effectively behave like lamps. "Water In Cylinder" uses the `WATER_IN_CYLINDERS_NORMALIZED` port, and has a range of 0 to 1, and "Cyl Cocks Popped" uses the `IS_CYLINDER_CRACKED` port, also with a range of 0 to 1. The temperature one is unused currently, but is set up in the base game locomotives to the range 0 to 1200.

> [!NOTE]
> If you have a tender engine, remember that the indicators used for the resource models already work for the reader.

### External Interactables

Once again, we repeat the process we just did for the external interactables.

# 3. Lamps

Lamps are setup almost the same way as the other (context menu -> wizard -> settings), and even have an indicator (to change the emission and light up objects), but rather than reading from generic ports, you want to read from specialised sim components, as they output specific state values to make the lamp behave the way it should.

In our case, we're not adding any to the interior, only the dummy in the interactables. First, let's make a lamp for the lubricator. Once we use the wizard, we'll need to create a dummy renderer. This is just an empty gameobject with an empty mesh filter, and a mesh renderer. Our lamp also won't produce any sound, so we can switch the mixer group to "None". Just like with controls and indicators, we add a `Loco Lamp Reader Proxy`, and we link this one to the "Automatic Lubricator".

We can just duplicate this dummy lamp and change the port to the oiling points one, and we have our oiling points dummy. Link it in the "Manual Lubricator" slot.

# 4. Oiling Points

Oiling points are a split setup between the interactables and the main prefab. This is so that the oiling points can be moved with the valve gear, because as controls, they cannot be in the main prefab, where the valve gear is. So, in the main prefab, we'll place a `Position Sync Provider` on each spot we want an oiling point in (for a total of 6, unless you changed that value). These will each "Sync Tag" field, which must be unique. This is what will tell each point the position it will be in. We'll match vanilla naming and just go with "o0", "o1", "o2", etc. Easy to remember.

> [!IMPORTANT]
> Only the position is matched, not the rotation.

Now on the interactables, we will not create the oiling points manually. You could, they're just a control and an indicator, with some sound effects and a `Position Sync Consumer Proxy` attached. However, that is a lot of work. So instead, we'll use the `Manual Oiling Point` component, which does all of this for your automatically. You just need to provide the correct sync tag, and chose which model to use. There is no need to position the cups to match the main prefab, as that will be done at runtime.

[`<< PREVIOUS STEP <<`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-7.-Locomotive-Simulation) [`>> NEXT STEP >>`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-9.-HUD%252C-Cab-and-Particles)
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

The firebox is a mix of control and indicator. The creation process is a bit complex so CCL provides a quick way to set one up through the context menu, so we'll do that and go through what each thing does.

Just like we did with the controls, we'll add a `Loco Indicators Reader Proxy` and link everything up. At this point, you may notice that there's quite a few indicators we don't have, and whose gauges don't really exist. So we'll create a bunch of dummy indicators (invisible gauges with an empty object as a needle) for them. Do remember some of these indicators are outside, in the interactables, so no need to make dummies for those.

> [!NOTE]
> If you have a tender engine, remember that the indicators used for the resource models already work for the reader.

[`<< PREVIOUS STEP <<`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-7.-Locomotive-Simulation)
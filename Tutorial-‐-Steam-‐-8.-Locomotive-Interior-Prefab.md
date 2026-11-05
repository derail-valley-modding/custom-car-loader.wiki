Besides the main prefab and the interactables, a locomotive also has an interior prefab. From a player's perspective, the latter 2 are almost the same. However, they behave in completely separate ways internally. The interactables are still active when outside the vehicle, while the interior gets deactivated as soon as the player steps out. This optimises a lot by disabling a ton of physics objects that could be active without need.

Let's start by creating a new prefab, and moving all our interior into it. Controls in the exterior and windows should all instead be moved to the external interactables.

<img alt="35 1-interior" src="https://github.com/user-attachments/assets/cad92405-c03e-4487-aff5-c7130d66f5a2" />

We'll link it in the livery too, so that it is detected and exported.

<img alt="35 2-link" src="https://github.com/user-attachments/assets/c6629579-9a99-410a-87d1-0fb9393ed622" />

Now in the main prefab, we'll instead add an empty object called `[interior LOD]`. DV will automatically detect it (and complain if you have an interior prefab but not this object), and it will be used as the anchor to spawn the interior and interactables prefabs. This usually means you should leave it at the origin of the prefab, unless all your prefabs have offsets.

Any objects under this one will be disabled when the interior prefab is loaded (you're on the locomotive), and then loaded back when you step out. Here you'll want to have the LODs for the interior of the locomotive (usually a static version of the cab and all controls at least).

# 1. Controls

Once again, let's add controls for everything. First, we start with the levers, as we already used those for the tender. There's a new component we'll be attaching to them: unlike the brakes, which will automatically (and always) display as percentages in the HUD, the rest of the controls may not do it. So we add one of the various control names components to the what we are working with: percentage for cylinder cocks, notched numbered for regulator...

Now, let's setup the rotary controls. These are quite similar to levers, but are better for valve-like controls. There are not many differences, only that you might want to go with a `Valve Hand Snapper Proxy` rather than a line snapper in most cases.

There's a thing we have do do however, and that is adding an invisible, dummy control for our main injector port. The HUD requires physical control objects to exist, and since our injector is actually 2 + 1 controls, we need that dummy for it to work. To ensure there's no weird conflicts, it will have double the amount of notches of the single injectors, and we'll double the mouse scroll so it goes 2 notches at once in the HUD, as if it was the doubled versions. We also don't need an interaction area, and we can disable the collider object (but leave it referenced so the game doesn't complain). We'll want to add the keybinds to this one, rather than the 2 individual injectors.

[`<< PREVIOUS STEP <<`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-7.-Locomotive-Simulation)
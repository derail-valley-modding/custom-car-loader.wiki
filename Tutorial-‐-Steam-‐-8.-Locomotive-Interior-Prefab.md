Besides the main prefab and the interactables, a locomotive also has an interior prefab. From a player's perspective, the latter 2 are almost the same. However, they behave in completely separate ways internally. The interactables are still active when outside the vehicle, while the interior gets deactivated as soon as the player steps out. This optimises a lot by disabling a ton of physics objects that could be active without need.

Let's start by creating a new prefab, and moving all our interior into it. Controls in the exterior and windows should all instead be moved to the external interactables.

<img width="543" height="488" alt="35-interior" src="https://github.com/user-attachments/assets/cad92405-c03e-4487-aff5-c7130d66f5a2" />

# 1. Controls

Once again, let's add controls for everything. First, we start with the levers, as we already used those for the tender. There's a new component we'll be attaching to them: unlike the brakes, which will automatically (and always) display as percentages in the HUD, the rest of the controls may not do it. So we add one of the various control names components to the what we are working with: percentage for cylinder cocks, notched numbered for regulator...

Now, let's setup the rotary controls.

[`<< PREVIOUS STEP <<`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-7.-Locomotive-Simulation)
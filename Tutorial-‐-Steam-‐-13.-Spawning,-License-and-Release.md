# 1. Spawning

Adding spawning to a loco is a simple process. On the first vehicle that should be spawned (in this case, only the locomotive), we set up where we want it to spawn, then we specify the rest of the pieces (in this case, the tender). There is no need to include the loco in this list as it is the vehicle which enables the rest to spawn with it.

<img alt="47-spawning" src="https://github.com/user-attachments/assets/8485d77f-b251-4107-a371-9903b141113e" />

This is then done for all places where you want to spawn the loco. You can hover the options to check track properties.

# 2. License

To add a license, you just need to write its ID in the cartype of all vehicles (loco + tender). This will make the locomotive require the license to be acquired to show up in the radio. This won't block the player from accessing an already spawned loco however.

To block access, we need to head to the loco prefab. Once again, we use the context menu to create a template license blocker. CCL will automatically fill in the reference to the loco's cab if it exists. Then all we need to do is adjust the collider to cover the locomotive.

<img alt="48-license_blocker" src="https://github.com/user-attachments/assets/21bdf9e9-7174-4c6e-88e0-7d3648e8a8d0" />

The tender doesn't require a license blocker.

# 3. Release

And with that the locomotive is ready to be released. There are a few things that weren't directly referenced in this tutorial that you should also consider:

* Livery icons.
* Demonstrator related options.
* Load testing.

You should prepare a place to hold a `repository.json` file in order to be able to automatically download updates. This file will have the download links for older and newer versions. If you have a web page for the mod (like nexus), you should also set it up.

[`<< PREVIOUS STEP <<`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-12.-Paints-and-Procedural-Materials)
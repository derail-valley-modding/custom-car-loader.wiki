The simulation is the core of locomotives in Derail Valley. For the tender, it's what lets it hold resources to share with the main locomotive.

# 1. Simulation Setup

### Sim Wizard

Back on the main prefab, use the context menu and select "Create Loco Simulation". In the wizard, we'll select the most appropriate simulation type for what we're making.

<img alt="15-sim_wizard" src="https://github.com/user-attachments/assets/a463c3d5-c78f-423a-a547-d5e9d367f133" />

And that's the simulation for the tender done. Almost at least. In this tutorial's example, there is no electric system, so we'll delete everything except `coal` and `water`. It is possible that CCL did not handle the component deletion automatically, so on `[sim]`, we'll check that there's nothing out of place (no empties in the execution order, and no port and port reference connections).

The `Sim Connections Definition Proxy` is what lets us define the simulation itself. The execution order holds references to the sim components, and the order they are updated in. The connections and port reference connections link the different components to transmit information. At this stage, the tender doesn't need any (if it had electrics, then there would be a connection for the dynamo to be connected to the fuse box).

Below this, there is the Base Controls Overrider. This is what handles the more important controls of the vehicle, and can set them to neutral when serviced. So while the tender has nothing to set, it is important to propagate it to the locomotive.

We'll dig deeper into the simulation when we get to the locomotive, but for now this is enough. Let's edit the sim components with our stats.

### Resources

We have 2 resources in the tender: coal and water.

Looking at the coal object, we'll see the `Resource Container Proxy`, which is our sim component. We change the values to match what our prototype has. CCL provides buttons on almost every sim component that lets you set the values the base game locomotives use, for ease of setup. In this one, we also get an addition display with the resource mass (in the case of both coal and water, the units are kg, so it'll match your value). In most cases, the default value should match the capacity (so that the tender spawns full).

<img alt="16 1-coal" src="https://github.com/user-attachments/assets/cb497652-36cf-4a1b-ad59-e2d80e59d6b1" />

Below it, there is the `Coal Pile Sim Controller Proxy`. The ports are automatically connected to the resource container by the wizard. These connections are *not* part of the Sim Connections Definition Proxy, because the controller is not a sim component. This is what defines how much a single shovel scoop has (yes, the same shovel has different capacities depending on which loco/tender you filled it in, for balance purposes).

Further down, we can see the `Broadcast Port Value Provider Proxy` components. These are the ones that make your tender able to share resources with the locomotive. The tags should ***not*** be changed, so they are the same on all tenders. This allows you to mix and match locomotives and tender without issues. The specific values shared (capacity and normalised amount) are used for the locomotive to display the tender coal in its own F4 HUD.

> [!TIP]
> If you're making an auxiliary tender, you should replace the broadcast proxies with a `Resource Sharer Controller`. This CCL component can share resources with *any* coupled vehicle that has a resource container of the same type.

For the water the setup is almost the same. However, there is a new component.

<img alt="16 2-water" src="https://github.com/user-attachments/assets/2f4d568e-a6d9-4e62-8493-e0462865f4ee" />

The `Broadcast Port Value Consumer Proxy` at the bottom is the component that *receives* the transmitted value, while the providers from before *send* the value instead. Unlike the coal transfer (by the shoveling controller), water is linked directly, so we must receive the consumption value. The resource container, once the consumption happens, sets the value to 0, which we must report back to the locomotive, thus we check the box that sends this change back. Once again, do not change the tags.

### Extra Controls

We'll now add the sim components for our extra controls. This is as simple as adding a new GameObject under `[sim]`, then adding the relevant sim component. In our case, we just want to use `External Control Definition Proxy`. Since we want to also save their positions between sessions (so in the save file), we check `Save State` on each.

<img alt="17-extra_controls" src="https://github.com/user-attachments/assets/de8f616a-8153-4e38-ba1b-13bc90a93771" />

And that's it. We have a working tender. If we export again, it should already work with the S282 (notice the water and coal values matching our new tender). The S282 will automatically couple with anything with its car kind set to tender, which makes it easy to test.

<img alt="18-ingame_s282" src="https://github.com/user-attachments/assets/28d9ad03-21bd-4ddb-ac4c-1b608ab798e1" />

For the next step, we'll get these new controls working correctly in the interactables.

[`<< PREVIOUS STEP <<`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-‐-Steam-‐-3.-Interactable-Basics) [`>> NEXT STEP >>`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-5.-Tender-Interactables)
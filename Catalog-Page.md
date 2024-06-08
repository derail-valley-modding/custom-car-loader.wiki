Optionally, you can include a catalog page with your rolling stock. Optional fields have a tooltip indicating so.

<img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/d9cd998b-3b14-42e7-89cc-fe2c3c679fd3" width="50%">

## Licenses

A vehicle can either be unlocked with a garage key or licenses, not both.

The `Car Type Id` field is used for rolling stock that spawns naturally in the world. As the spawning is defined by livery, but the game expects train types on spawn chance calculations, you have to input the ID of the vehicle manually.

## Spawn locations

Next to the licenses and below the header are the spawn locations and rates. CCL will automatically calculate the chances from your installed mods, so what you see in-game may change between sessions.

| Bar colour | Spawn chance |
| ---------- | ------------ |
| ![spawn_99+](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/2820ac6f-2977-4e80-bbdf-c9cfd2f5a8e0) | Chance to spawn at MF is >= 99% |
| ![spawn_50+](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/ff65b383-4c76-47f0-b2fc-bb7df3cd72fa) | Chance to spawn at HB is >= 50% and < 99% |
| ![spawn_0+](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/feaa32fd-7894-47cc-86ba-40bb2497a047) | Chance to spawn at FF is < 50% |
| ![spawn_none](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/1b7965e9-b5c5-4ac7-ba83-c669c1c6f87b) | Cannot spawn at the station (in this case, FM) |

> [!IMPORTANT]
> Spawn locations will only show up on the base map. Custom maps will have the can't spawn icon on all stations.

## Diagram

The diagram section is composed by 3 things:

### Layout

This is a prefab for the vehicle schematic. It has the icons and bogie layouts. The parts that compose the diagram have an optional field to help align them, but you do not need to use it. Bogies are locked to a certain height.

There is no limit to the number of bogies or icons you can have in each diagram.

> [!NOTE]
> It is recommended to fill out the next 2 sections before creating the layout, as CCL can automatically prepare all needed components from this info.

### Extras

Here you can find the non movable parts of the diagram, like vehicle size, weight and cost.

### Tech List

The tech list shows a quick overview of the vehicle's components (propulsion, braking, etc).

You can include up to 7 different icons, but each isn't limited to one technology only (a example is the DE2, where the `External Control Interface` icon is described as "MU cable, Remote" for 2 different technologies). You can also repeat icons (the BE2 uses the same icon for its battery and transmission).

To help filling the tech list faster, the button `Try to set appropriate types` will automatically fill the `Type` field for certain icons (only if they are empty, so it will not replace an text already in it).

After it is filled, the button `Create diagram` will automatically create a diagram prefab in the same folder as your catalog page.

## Scores

This controls the 4 score tables at the bottom of the catalog page. Assign the scores you feel are fair.

> [!IMPORTANT]
> The `Total Score Display` field should be set to `Average` if and only if all the scores of a table are of type `Score`. If it is a mix of `Score` and `Not Applicable` (like the handcar), it should be set to `Not Applicable`. In all other cases it should be set to none.
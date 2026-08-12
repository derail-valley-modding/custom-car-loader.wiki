A car in Derail Valley must always have 2 bogies.

If you do not want to use custom bogies, all you need to do is position them in the correct locations.

If you do want to use your own custom bogies, select the `Custom` option in the car livery, and follow the structure and instructions outlined in the rest of this page.

<details>
<summary>Wheel radii for vanilla bogies</summary>

* Default: 0.459m
* DE2: 0.5025m
* DE6: 0.5335m
* DH4: 0.535m
* DM3: 0.536m
* DM1U: 0.42m
* S060: 0.712m
* S282: 0.712m
  * Front axle: 0.355m
  * Rear axle: 0.575m
* Handcar: 0.290m
* Microshunter: 0.325m
</details>

<details>
<summary>Vanilla bogie models</summary>

The small rectangle indicates the pivot of the bogie only, it is not part of the model.

<table>
  <thead><tr>
    <th width="33%">Default</th>
    <th width="33%">DH4</th>
    <th width="33%">DE6</th>
  </tr></thead>
  <tbody><tr>
    <td><img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/420e1061-e95c-4b33-b015-43d3f5401957"/></td>
    <td><img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/cf5a56c3-d025-4603-9c1b-309ffa7b9d20"/></td>
    <td><img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/d5d5a706-1937-4108-a853-e14cffcafe38"/></td>
  </tr></tbody>
  <thead><tr>
    <th>DE2</th>
    <th>Handcar Front</th>
    <th>Handcar Rear</th>
  </tr></thead>
  <tbody><tr>
    <td><img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/008cea27-242f-4ac7-91cf-2a9d457f0dba"/></td>
    <td><img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/91d68eea-0357-48a8-9f58-eef86e9a113c"/></td>
    <td><img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/3fd0bc57-ba98-4603-acff-d4f7cccf3dbf"/></td>
  </tr></tbody>
  <thead><tr>
    <th>S282 Front</th>
    <th>S282 Rear</th>
    <th>Microshunter</th>
  </tr></thead>
  <tbody><tr>
    <td><img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/9f54c4f1-878f-4108-b59a-7a11b3bdc332"/></td>
    <td><img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/63f7550b-c96d-446b-b175-18b94ce3c6f6"/></td>
    <td><img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/8df1bd8e-6d36-497b-a113-8de669dd23be"/></td>
  </tr></tbody>
</table>

The S282's bogies are very offset from the centre and include extra, invisible axles. You are encouraged to not use them. If you want to use those models, you can instead make use of [Grabbers](https://github.com/derail-valley-modding/custom-car-loader/wiki/Grabbers).
</details>

> [!NOTE]
> If you're using vanilla bogies other than the default, don't forget to adjust the wheel size or the rotation will look wrong.

## Example custom bogie object structure:

* BogieF
  * bogie_car
    * [axle]
    * bogie2brakes
      * Bogie2BrakePads
    * Other meshes part of the bogie structure

The top transform must be named BogieF or BogieR. The single child must be named bogie_car (to be detected by the TrainCar script in-game). If your custom bogie needs to be moved up or down, bogie_car can be adjusted in the y axis (only move BogieF and BogieR in the z axis).

\* The meshes in this example can be replaced with multiple different transforms for each LOD, and controlled with a LODGroup component on bogie_car.

<details>
<summary>Example setup for a custom bogie with 3 axles</summary>

![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/c08d9d43-0160-4830-a44d-4a10444e562a)
</details>

> [!IMPORTANT]
> The base transforms BogieF and BogieR ***must*** stay at `y = 0` but can be moved along the Z axis.

> [!IMPORTANT]
> Keep the names BogieF and BogieR so they can be properly replaced in-game.

## [axle]

Your bogie can have any number of axles. They must all have the name `[axle]` to be detected properly.
This is the transform that rotates as your car moves. The actual meshes for your axles should be children of this GameObject.

## Bogie2BrakePads

This GameObject should have the mesh for the brake pads. If you want/need to have multiple meshes, you can put them as children of this GameObject, and they will all be treated as brake pads.

## Brake glows

Following the bogie structure from above, brake glows are automatically setup. However, that may not be enough on certain occasions. For those situations, you can add the `ExtraBrakeRenderers` component to the root of the prefab, and assign any number of mesh renderers you also want to glow to it.

If you want to make the brake pads glow with custom colours, you can assign the `CustomBrakeGlow` component to the root of the prefab too. The gradient should start at black with 0 intensity to correctly display.

> [!IMPORTANT]
> The material used for brake pads needs both the `Emission` and `Enable GPU Instancing` properties set to true, and `Global Illumination` set to none.
>
> It is safe to share the same material with the rest of the bogie (bogie parts and axles).

## Bogie Colliders

The colliders on bogies are 2 capsules under the [colliders] GameObject. Check the [colliders page](https://github.com/katycat5e/DVCustomCarLoader/wiki/Colliders) for more information about proper setup.

## Wheel Sparks

All cars in Derail Valley can produce wheel sparks (for example, braking too hard during the rain, causing the wheels to slide). CCL will automatically set them up for you in most cases (using default bogies, or custom bogies following the standard structure). If you are using non standard wheel setups, you can add a `WheelSlideSparksControllerProxy` component to any object in the prefab (we recommend creating a new object named `[wheel sparks]`, and adding the component to it, to match the vanilla structure).

Now, you can add GameObjects to any place where you want wheel sparks, not just on the bogies. This can be used to add sparks for wheels on the locomotive frame itself like the S282, S060 or DM3. If you click `Auto Setup` in the component, CCL will find all axles in your bogies and add contact points for the sparks automatically.

## Powered wheels

To have powered wheels you should include the `PoweredWheelsManagerProxy` component in your prefab. In this component, you should link the axle transforms of your wheels, visible or invisible (if they're animation driven as outlined below).

Those transforms will in turn need a `PoweredWheelsProxy` component.

> [!IMPORTANT]
> To have powered wheels you need a simulation on your car.

> [!IMPORTANT]
> Get Wheels From Default Bogies will only work on default bogies that are powered.

## Other types of wheels

If you want to use wheels that are not part of bogies, please follow the instructions [in this page](https://github.com/derail-valley-modding/custom-car-loader/wiki/Lighting,-Animations,-&-Effects#wheels).

Even if they are not part of the bogies themselves, you should still have an empty [axle] GameObject at their position, for a more accurate physics simulation. As an example, the DM3 has 2 invisible bogies, with 2 axles matching the wheel positions in the front bogie, and another axle in the rear bogie.
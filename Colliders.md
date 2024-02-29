# Prefab Collider Structure
The colliders for a custom car follow the following structure:
* [colliders]
  * [collision]
    * Child colliders
  * [walkable]
    * Child colliders
  * [items]
    * Child colliders
  * [camera dampening]
    * Child colliders
  * [bogies]
    * (Component: CapsuleCollider)
    * (Component: CapsuleCollider)

> [!IMPORTANT]
> Both `[colliders]` and `[collision]` **MUST** be at the origin, with no rotation and no scale applied.
> 
> ![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/7b3815fd-9c38-4e0b-afff-6a346e584ad1)

## [collision]
![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/2e9c5f2c-34c7-4a9a-8dc8-8ffdf260e22c)

This is the collider of your car with the world. It's the most simple, usually just a single box around the entire car.
Make sure there is enough spacing between this collider and the floor, or the car may have issues moving and around gradient changes.

## [walkable]
![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/8871f6b0-c5cb-4849-a88e-c498857fe00e)

This is the collider of the car with the player. It's usually more tight fitting than [collision].
To mimic vanilla behaviour, it is possible to add the component `TeleportArcPassThroughProxy` to children of this GameObject, which will allow the teleport arc to go through these colliders, while still blocking movement. It is used in the colliders covering the buffer stems and railings.

<details>
<summary>Colliders using <c>TeleportArcPassThroughProxy</c> in this example</summary>

![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/b99a01a5-bc9f-4df3-a96a-d53f6351d7af)
</details>

## [items] (optional)
![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/3e8b06ff-6a32-4eb8-b49a-0b179317dbef)

This is the collider of the car with items, used while holding, placing or dropping them. It's even tighter fitting than the [walkable] colliders.

> [!NOTE]
> This is **OPTIONAL**. If you do not want to create this set of colliders, do not include the GameObject and CCL will automatically copy the [walkable] colliders for this purpose.

## [camera dampening]
![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/5d0e78e9-aa08-4d30-a21f-37a388361ec2)

We are not sure about what this collider is for, but it has a similar setup to [collision]. It should at least cover all the inner parts of the car.

## [bogies]
![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/9c31fdc5-f692-4f16-85ae-9f6545c244c8)

These consist of two CapsuleCollider components on the [colliders].[bogies] transform. The are aligned with the outermost axle, running transverse to the car (round ends pointing out toward rails). The radius and width are set up to match up with the wheel riding surfaces if the capsule was centered around an axle.

<details>
<summary>Aligned colliders example</summary>

![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/87758a89-1538-434a-ad33-a65b34b1f848)
</details>

> [!TIP]
> Press the `Align Bogie Colliders` button on your livery to automatically align the colliders to the outermost axles. If you are using vanilla bogies, they may look odd but will match the bogies ingame.
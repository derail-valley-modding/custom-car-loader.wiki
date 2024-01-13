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

## [collision]
![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/f5208b78-4a24-483a-b2d8-e01a48aeb9da)

This is the collider of your car with the world. It's the most simple, usually just a single box around the entire car.
Make sure there is enough spacing between this collider and the floor, or the car may have issues moving and around gradient changes.

## [walkable]
![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/2570a92e-8ef5-48ca-97fe-6cf0ba8ce102)

This is the collider of the car with the player. It's usually more tight fitting than [collision].
To mimic vanilla behaviour, it is possible to add the component `TeleportArcPassThroughProxy` to children of this GameObject, which will allow the teleport arc to go through these colliders, while still blocking movement. It is used in the colliders covering the buffer stems and railings.

## [items] (optional)
![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/79a62251-ca7c-4ad2-8ec1-7f19ca7474bb)

This is the collider of the car with items, used while holding, placing or dropping them. It's even tighter fitting than the [walkable] colliders.
This is **OPTIONAL**. If you do not want to create this set of colliders, do not include the GameObject and CCL will automatically copy the [walkable] colliders and use them instead.

## [camera dampening]
![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/79f0f87e-ec6a-4dce-9ff7-4334de07a8f0)

We are not sure about what this collider is for, but it has a similar setup to [collision]. It should at least cover all the inner parts of the car.

## [bogies]
![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/0c4a19b9-5800-4332-8f67-e5a12c76b927)

These consist of two CapsuleCollider components on the [colliders].[bogies] transform. The are aligned with the outermost axle, running transverse to the car (round ends pointing out toward rails). The radius and width are set up to match up with the wheel riding surfaces if the capsule was centered around an axle.

Aligned colliders example:

![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/87758a89-1538-434a-ad33-a65b34b1f848)

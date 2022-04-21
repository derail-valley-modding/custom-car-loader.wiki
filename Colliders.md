# Prefab Collider Structure
* [colliders]
  * [collision] - *set tag on object to MainTriggerCollider (tag 8)*
    * (Component: BoxCollider) *
  * [walkable] **
    * walkable_deck
      * (Component: BoxCollider)
    * walkable_capsule
      * (Component: CapsuleCollider)
  * [items]
    * *seems like children are copy of [walkable] - if these are excluded from the prefab, CCL will use a copy of [walkable]*
  * [camera dampening]
    * GameObject_1
      * (Component: BoxCollider) - unsure of purpose
  * [bogies] **
    * (Component: CapsuleCollider)
    * (Component: CapsuleCollider)
* [cab]
  * teleport_indicator
    * (Components: MeshFilter & MeshRenderer) - *this is the mesh that will be displayed when hovering the mouse over the cab*
  * collider
    * (Component: BoxCollider) - *trigger for cab teleport indication, must have isTrigger = true to not break cab interior!*

\* This seems to be the general bounds of the car, enclosing the main mesh, and is used for the spawner/clear car outlines

![[collision] Collider Example](https://foxden.cc/static/derail_valley/CCL/collision_bounds.png)

\** Children of the [walkable] transform define the player's collision bounds for the car; this is generally more detailed than [collision] and can include details like the buffer posts.

![Walkable Collider Example](https://foxden.cc/static/derail_valley/CCL/walkable_bounds.png)

\*** Bogie colliders are required for custom bogies, since they won't be copied from the base car type. These consist of two CapsuleCollider components on the [colliders].[bogies] transform. The capsules sit centered on the bogie, running transverse to the car (round ends pointing out toward rails). The radius and width are set up to match up with the wheel riding surfaces if the capsule was centered around an axle.

Demonstration of proper bogie collider shape:

![Bogie Collider Shape](https://foxden.cc/static/derail_valley/CCL/bogie_collider_shape.png)

Proper final alignment of bogie colliders (use "Align colliders to bogies" button):

![Bogie Collider Alignment](https://foxden.cc/static/derail_valley/CCL/bogie_collider_aligned.png)
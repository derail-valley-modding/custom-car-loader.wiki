# 1. Car Plates and Colliders

The easiest part to setup are the car plates. These are the `[car plate anchor1]` and `[car plate anchor2]` objects already in your prefab's structure. You can have either both, one of them, or none. You cannot add more.

For the colliders, please refer to the [Collider page](https://github.com/derail-valley-modding/custom-car-loader/wiki/Colliders). It explains the function of each type and how they should look like. We will cover the bogie colliders in the next step, so leave them as they were for now.

### Ladders

To make working ladders, we just cover the general ladder area with a box collider marked as trigger, and add the `Ladder` script. A gizmo will be drawn showing the upwards direction. Make sure the green arrows are always outside the object you want to climb.

<img alt="8 0-ladders" src="https://github.com/user-attachments/assets/b5bd7095-4e05-4dfb-90f8-10f00530a352" />

# 2. Bogies

Everything in Derail Valley has 2 bogies. So even with this fixed wheel example, we must set it up as 2 bogies for correct physics behaviour.

> [!TIP]
> Check the [Bogie page](https://github.com/derail-valley-modding/custom-car-loader/wiki/Bogies) for more information.

### Structure

First, we align the `BogieF` and `BogieR` to the outermost axles of the tender.

<img alt="8 1-bogie_alignment" src="https://github.com/user-attachments/assets/78c57ab3-e8be-4d9d-86db-4bf6e7a9efc9" />

> [!NOTE]
> If you have regular bogies, just align them with the pivots instead, the same way you'd do any regular wagon.

> [!TIP]
> You can align in other ways too. The DM3 and S060 both align the rear axle and the middle of the 2 front ones instead.

Now we remove what we don't need, and align the `[axle]` objects with our wheels. Since nothing here will actually pivot, we don't even keep the contacts, and will add them where our model is. Let's also head to the `CustomCarType` of the tender and set the wheel radius.

<img alt="8 2-bogie_structure" src="https://github.com/user-attachments/assets/a88bb543-cc1a-4b0b-966a-9d1573a45c1c" />

<img alt="8 3-wheel_radius" src="https://github.com/user-attachments/assets/7d469dde-deab-4c63-88d8-9d344431e885" />

You may also notice we disabled "Use Default Wheel Rotation". This is because our wheels aren't actually in the bogies, so we need another component for them. If your tender has regular bogies, leave that option checked.

Once that is done, we can click the "Align Bogie Colliders" in our livery to automatically align the colliders we didn't in the previous step.

### Code Rotation

Now we must set up the rotation manually. Unlike what the name of this section might suggest, we don't need to code. We create a new object under the prefab and assign the relevant rotation component, in this case, via code. This rotates the wheels without requiring an animation, which is more expensive.

<img alt="9 1-wheel_rotation" src="https://github.com/user-attachments/assets/4200b16e-54b0-4673-b1db-425b5688b805" />

Once assigned, your prefab should display gizmos for the wheels. Radius matches the one you've set in the `CustomCarType` asset. The option "Affected By Wheel Slide" effectively tells this component that when you brake and the wheels lock, they'll stop rotating. If the wheels have no brakes, this option should be unchecked. You can also combine multiple components of this type for different radius wheels and combinations of braked/unbraked axles.

### Effects

At the root of the prefab, we'll add an `Extra Brake Renderers` component. This will let us assign the static brake shoes to it for them to glow.

We'll create a new object named `[wheel sparks]`, and add the `Custom Wheel Slide Sparks` component to it. CCL would use the objects in `ContactPoints` by default, but those pivot with the bogies, which we do not want. After clicking `Auto Setup`, we've returned to that point, so let's move the new transforms near our wheels so that they do not move anymore.

<img alt="9 2-wheel_sparks" src="https://github.com/user-attachments/assets/49078fc5-4bd1-4def-a593-8240dc202eb9" />

With this, the bogie setup is complete.

# 3. Couplers and Buffers

First, we can delete the dummy objects under the `[BufferStems]` object, and move our own from the model to here.

### Couplers

Couplers can be simple or tricky. In this case, they will be a bit tricky.

The front coupler is simpler. We don't want it to be visible at all, so we only have to align the front of the buffers with where the coupling will take place. When the loco is ready, we'll see if it looks good or not, and adjust if needed.

<img alt="10 1-front_coupler" src="https://github.com/user-attachments/assets/ac0fd290-08d1-4aed-8592-a3b67ba776ae" />

In the livery asset, we'll check the "Hide Front Coupler" option.

For the rear coupler, we'll first line up the hook plate to our model. That's the part that cannot be moved, making it what defines how we change the rest. As the positioning isn't exactly matching, we'll hide the hook plates in the livery settings. We'll also move the brake hose a bit so it is in a better position, which means also checking the "Use Custom Hose Positions" option. There is no MU cable, so we leave that one alone.

<img alt="10 2-rear_coupler" src="https://github.com/user-attachments/assets/becca82a-fba2-4abf-8962-46efd857ffa9" />

Afterwards, we'll replace the buffers with our own. From the image above, you might've noticed they are not exactly aligned with the default positions. The first thing is moving the buffer pads model into the coupler object, and naming them to match the existing dummies (`Buffer_RL`/`Buffer_RR`).

Finally, we align the anchors to the new buffers.

<img alt="10 3-rear_buffers" src="https://github.com/user-attachments/assets/e83cfe3e-bc22-4bc8-a8d4-de5e0a82b2aa" />


> [!IMPORTANT]
> When moving coupler objects, move the green highlighted ones, not the models themselves.
>
> <img alt="valid_movables_hoses" src="https://github.com/user-attachments/assets/bb4a7d6d-b0f5-4c2e-a3f7-ad876b343f38" />
>
> Objects highlighted can be moved for custom positions. The root object can only be moved in the Z (blue) axis.


With this, we can have slightly shorter buffers compared to the regular rolling stock without issues. If we were to export (we already have a basic piece of rolling stock that works in the game), this is how it'd look like:

<img alt="buffer action" src="https://github.com/user-attachments/assets/fcc29d83-9d68-47ec-aa6e-397172f9a62a" />

And with this step, we already have all the basics done, and will start looking at the interactables.

[`<< PREVIOUS STEP <<`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-1.-Basics) [`>> NEXT STEP >>`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-3.-Interactable-Basics)
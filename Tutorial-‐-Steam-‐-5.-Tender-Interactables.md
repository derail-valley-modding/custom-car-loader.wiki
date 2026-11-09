# 1. More Controls

Let's start by adding the controls for the new objects. The process is the same one that we used for the handbrake, except that we will use ports this time.

<img alt="19 1-door_wizard" src="https://github.com/user-attachments/assets/9c6af866-fd4b-4307-a766-daaf1ca2cb19" />

For that door, I have disabled the static interaction area creation. Doors shouldn't really have them or they will block mouse interaction even when open.

<img alt="19 2-hatch_colliders" src="https://github.com/user-attachments/assets/b4e365e2-abe9-4339-bf4a-c5bdacd84602" />

Remember that you can use multiple colliders to make complex shapes.

For the water scoop control, I want to add an animation, that is directly tied to the control. This means we need a way to translate the control's position to that animation. First, let's bring in our animated objects in, and add the animator. Next, we can add the `HJAF Driven Animation Proxy`, where we link our animator and the control that has a HJAF (remember to set up the control as usual). A HJAF (Hinge Joint Angle Fix) is an object DV attaches to levers, rotaries, toggle switches and wheels that makes it able to read out a percentage of the control's position directly from the object, rather than using the port. In practice, this means the animation plays smoothly, rather than only updating when the port is updated (which only happens when the notch is changed).

<img alt="20 1-scoop_animator" src="https://github.com/user-attachments/assets/af118349-503e-42d4-99bb-77bbf44b4a7c" />

Now we head over to the animator and add a parameter that matches the one we set in the component (in this case `Main`). We'll set it so the "Cycle Offset" of the animation uses it, so the position matches the percentage. We also set the animation's speed to 0, so that it doesn't play as a regular animation.

<img alt="20 2-animator" src="https://github.com/user-attachments/assets/3fa81e17-eeec-4433-80db-a58cda5c12fc" />

> [!IMPORTANT]
> Animation not playing correctly ingame? Try turning on "Loop Time" in the asset of your animation.

> [!TIP]
> Animation isn't exactly the way you made it? You can turn off animation compression in the asset of your animation.

Now, let's work on the door. This one has a fairly complex animation, and unfortunately this means using a standard control will not work nicely. We could have an invisble lever that would fake the motion, but personally it feels a bit off, so instead we're going to prepare a new trick with animations: a button. Instead of the wizard, we manually create the objects required for the button, separately from the door object.

<img alt="21 1-button" src="https://github.com/user-attachments/assets/0dac326b-1617-4ba7-bf32-968d5c8dc554" />

Notice that it is set as a toggle, without rigidbody and joints, and with touch disabled. This means you need to actually interact with it rather than push it with your hand, which would be awkward. The toggle setting makes it so you interact with it again to turn it off, and since it is invisible, we don't need any physics. Afterwards, add the `Interactable Port Feeder Proxy`, and select the right port.

For the animation, we do the same but instead of a `HJAF Driven Animation Proxy`, we use an `Animator Port Reader`. Notice how it doesn't link with the animator the same way as the other component. Instead, it needs to be in the same object as the `Animator` component. Change the settings to set a parameter rather than changing the time.

<img width="494" height="366" alt="21 2-animator" src="https://github.com/user-attachments/assets/5020c922-d35f-48f9-8ba9-8d3e74c677d4" />

Now we'll configure the controller. We need a default (door closed) state, an opening state, an open state, and a closing state. We can use the same animation for all 4, by setting different animation speeds (0, 1, 0 and -1 respectively). The trick for this to work are the transitions. We'll use the parameter we defined as the key to trigger the transitions.

<img alt="21 3-controller_transition_1" src="https://github.com/user-attachments/assets/99091342-3f67-4c71-a587-6338cec23cf7" />

<img alt="21 4-controller_transition_2" src="https://github.com/user-attachments/assets/8800bc27-d61f-44d2-9603-c0dde91d3075" />

Please note the settings: exit time and interruptions are important so that we can change state correctly and not skip to the ends. We do the same for the other 2 transitions, but we reverse the condition so that it happens when the button is reset.

> [!IMPORTANT]
> If you're using the same animation, please set the cycle offset to 0.999 and not 1 to use the last frame. Otherwise, it'll show the first frame.

Now we add the colliders to our animated objects, so that they move with it. Unfortunately, we run into a limitation of DV here: the colliders must also be children of the control, or it won't be able to detect it. Luckily, the button doesn't move, so we can safely set them as children. We'll also add the `Highlight Tag Proxy` script. This allows us to highlight multiple objects, rather than just the first renderer under the control.

<img alt="21 5-highlight" src="https://github.com/user-attachments/assets/036aedb4-eee5-4171-a623-2a9341d3e846" />

# 2. Resource Receptacles

We're getting to close to a finished tender. However, it still lacks functionality. So let's add the receptacles for the resources (coal and water), so that we may manually service the tender. It's just a simple box collider covering the area where the resource is filled, with a `Loco Resource Receiver Proxy`, and an `Interior Non Standard Layer Proxy`.

<img alt="22 1-coal_refill" src="https://github.com/user-attachments/assets/4b272a10-b2c4-4ae1-bf68-5a8131eb7d8f" />

However, this lets us refill even if the tank hatch is closed. All we need to do to stop it is add a new collider under our hatch control that completely covers the water refill collider.

<img alt="22 2-hatch_water_block" src="https://github.com/user-attachments/assets/c36e01f8-aa2e-47a0-b2df-08edfb1c7ac6" />

Now, let's add a coal pile (remember the coal pile controller in the sim?), which is where our shovel can take coal from. We match the coal mass to the one in the controller. We add a component to set its layer to be the interior.

<img alt="23-coal_pile" src="https://github.com/user-attachments/assets/d50c3280-9dc0-4cc7-979f-453295a976ff" />

We duplicate this object with only the collider and the `Interior Non Standard Layer Proxy`, and set it as a child, with the layer changed to Inventory. This ensures the shovel works both when held in desktop and VR. In the main object, we add this child collider to the list of colliders in `Item Use Target Proxy`. This is a script that makes items used on the child colliders instead change target to this object, so all of them work with a single setup.

# 3. Indicators

The final piece of the tender will be the indicators. These are what will tell us the amount of resources we have in it, in a visual way.

For the water, I'll use a scaler. A simple cube makes up the water itself, however we cannot use it as is.

<img alt="24 1-wizard" src="https://github.com/user-attachments/assets/208d3950-f7d4-408b-a3c0-23498c66c8bb" />

Let's add a dummy transform right below the floor of the water tank, then set our water as a child of it. If the indicator object itself has a scale, let's reset it so that the water cube itself is scaled instead. We also keep this scaler object with a scale of 1 for easy setup.

<img alt="24 2-scaler" src="https://github.com/user-attachments/assets/b6be6cca-e086-432c-92ad-fa51dcc9140a" />

We can now setup the indicator to scale the scaler object, which should make CCL draw a gizmo around your object. Our objective is for it to flatten as the water approaches 0, so let's set the start scale to (1, 0, 1). We are using the normalised amount, so our range goes from 0 to 1. In the port reader, we can set the range scaler to the capacity for completeness. Remember that start is for the minimum value, and end for the maximum.

<img alt="24 3-indicator" src="https://github.com/user-attachments/assets/2e6c72a2-9702-4f18-8220-9897d82f5958" />

> [!IMPORTANT]
> Set the location of the indicators where you want the tutorial to point at them! This might mean the indicator script is outside the indicated resource.

This tender has an additional indicator near the cab, so time to set it up. For it, we'll do some multi-layered indicator trickery, to match a shape it follows.

Using the wizard, I'll use a gauge type this time. Using an empty gameobject I can fake a very long needle to follow a curved shape. Unfortunately, the top of this gauge doesn't follow that curve anymore, so we'll need a 2nd indicator here. Notice how the green line lines up with our current position.

<img alt="25 1-gauge" src="https://github.com/user-attachments/assets/00122b30-6c9f-4ca4-82dc-d003f85a5159" />

So for this second bit, I added a slider, which will shift the little piece closer, which should make it follow the gauge better. With a bit of math, I make it so it only starts moving at the point where the shape changes (the neutral position in this setup).

<img alt="25 2-slider" src="https://github.com/user-attachments/assets/87eda9c4-0054-4ebc-98de-009aa431fc3b" />

If it doesn't work nicely, this may get replaced with a simpler gauge, but for now, it shows how you can nest indicators for interesting effects.

Let's then make our coal indicator. I have 5 models of coal, at various consumption stages. This means I'll need a model changer indicator, which will swap models as the coal amount changes. For this one, it's easier to make the indicator object manually.

<img alt="26 1-model_changer" src="https://github.com/user-attachments/assets/21e30e9b-ec26-4dbd-b09a-70b01318bc7f" />

The models are orderered in the array from least amount to most amount of coal. The percentages show when the changes happen. Notice how there's 1 less value: that is because there's an implicit change to no model when the amount is 0, thus we have 4 boundaries between 5 objects. Now we add colliders, so that the coal is actually physical.

<img alt="26 2-colliders" src="https://github.com/user-attachments/assets/5253e4af-e8f4-4c56-99c0-72971fb1bd7e" />

For the item colliders, we simply attach the already known `Interior Non Standard Layer Proxy`, and set it to `Train_Interior`. For the walkable, we instead set it to `Train_Walkable`. We repeat this step for all models. Once that is done, we must disable the models for the component to work correctly (do not disable the collider objects, only the objects you've linked in the model changer). We can now add the `Set Physics Material` component to an object (usually the parent of all colliders you want to affect), and link our walkable colliders to it.

<img alt="26 3-physics_material" src="https://github.com/user-attachments/assets/e3f12edb-4cd7-4e13-8119-549e809c16b5" />

This will change the sound that plays when the player steps on the coal, which helps with immersion.

# 4. References and Labels

Now that everything works, we need to provide some helper components. We'll add a `Loco Indicator Reader Proxy` to the root of the interactables, and link our coal and water indicators to it (the "Tender Coal Level" and "Tender Water Level"). This will ensure the tutorial can find them.

We'll also add the labels for the controls that need them. For this, just use the context menu again, select "Add Label", and set the translation key.

And success! Our tender is fully working! Visually, we can do a few more things, but we'll leave that for after the locomotive. So export your tender, play with it ingame, and take a break to recover before we move into the real business.

### Extra Bit

Just like we did for the resource receptables, the layer of the colliders can be changed to interact with different things. We can use this to add some extra colliders on our tender doors that block the player. So just duplicate the existing colliders (only the ones relevant for blocking the player), and use the `Interior Non Standard Layer Proxy` to set them to the walkable layer.

[`<< PREVIOUS STEP <<`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-4.-Simulation-Basics) [`>> NEXT STEP >>`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-6.-Locomotive-Prefab-Basics)
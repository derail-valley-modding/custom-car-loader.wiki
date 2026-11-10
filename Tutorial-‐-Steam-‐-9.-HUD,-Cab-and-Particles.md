# 1. HUD

As it stands, we could already export the locomotive and have a fully functional engine. However, we aren't really supporting any comfort players, and testing is also troublesome if we don't have the HUD. So let's add it.

If you've been following the tutorial correctly, you've added the loco controls/indicators/lamps readers. In truth, that was already 50% of the setup done. All we're missing now is setting up the HUD itself, and testing to see which controls need to be reversed.

### HUD Config

Let's right click the project assets and create a new "HUD Layout". We're not going to use the S282 or S060, as we have quite a few different things (like the lack of dynamo and headlights), so select "Custom" in the HUD Type dropdown.

We can use the quick setup buttons to quickly add all the steam basics. We also add the correct brake layout. Now it's just a matter of going through each section and ensuring the controls and displays we want are active.

Now, we just need to link the HUD asset in the car type, and that's done.

### Reverse Controls

For this next part, we'll need to export the locomotive and look at it ingame. First, test the controls physically, and ensure they behave the way you expect them to. If something moves the wrong way when you scroll with the mouse, you can just change the scroll amount to negative in the control's settings. Once you've adjusted all of them, we'll export again, and this time we'll scroll the controls through the HUD. If there are any scrolling the wrong way, we add that control to the "Reverse Direction List" in the Interior Controls Manager, that you've added to the interior prefab.

<img alt="41-icm" src="https://github.com/user-attachments/assets/d1483e54-9703-40f4-8d07-3d350cd44aba" />

> [!NOTE]
> If the brake cutout button is not working, it will need to be placed in the reverse list. This is a quirk of how the game implements the HUD for it behind the scenes.

Once you're satisfied, the HUD is done.

# 2. Cab

[`<< PREVIOUS STEP <<`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-8.-Locomotive-Interior-and-Interactables-Prefabs)
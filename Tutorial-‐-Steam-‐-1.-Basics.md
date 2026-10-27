This is the beginning of the steam engine tutorial. It will cover setting up a steam locomotive and her tender from scratch. Once again, you should be somewhat familiar with the Unity editor to follow this tutorial.

While it covers an engine + tender pair, the same basic principles apply for tank engines. A note will be made when there are major divergences.

# 1. Wizard and Importing

### Locomotive

For starters, we do the same setup as all other custom rolling stock: opening the wizard from the menu and filling in the basic information.

<img alt="1-wizard" src="https://github.com/user-attachments/assets/5de4de85-a68f-4e5e-b40a-758398e09d5f" />

CCL should now have created a folder with the basic items. Afterwards, import your model and/or textures. It is recommended to use a portable file format (`.fbx`). Formats like `.blend` are a lot larger, filled with unnecessary content and may not be openable in other machines, making them unsuitable for actually sharing the model.

It does not matter how you organise your files from here, so you aren't required to follow the same file structure as this tutorial.

<img alt="2-import" src="https://github.com/user-attachments/assets/2696370c-5af5-4405-9471-1adde37aa511" />

Once in, I recommend extracting the materials. You can create them manually too, but do not keep the automatically generated ones from the imported file. This lets you modify them with ease.

<img alt="3-mat_extract" src="https://github.com/user-attachments/assets/a4a9fe52-9710-42ef-8a7b-7ab6e158451a" />

Once extracted, you can assign the rest of the textures. This will already make a major difference in the looks of your model, which I find helps with motivation.

<img alt="4-quick_mat" src="https://github.com/user-attachments/assets/0b527bf1-d50b-4191-a3d2-33f3c98d1282" />

### Tender

> [!NOTE]
> You can skip this part for tank engines.

If your locomotive has a tender, we'll repeat these steps. Notice however the change: we no longer select the "Create Pack" option, since the tender will be part of the same pack as the locomotive.

<img alt="5-wizard_tender" src="https://github.com/user-attachments/assets/b250b1d2-1e30-4afb-824c-db8ca06f610f" />

### Pack and Structure

If we have a tender, we now link it in the pack. To make things easier, I recommend setting up a similar folder structure too.

<img width="493" height="887" alt="6-pack" src="https://github.com/user-attachments/assets/44f14933-ec46-462e-8eab-c24da4da20d4" />

# 2. Prefab Model

Now that we have the basic Unity structure setup, it's time to add our models to the prefabs. For now, we will only do the tender, as it is much simpler.

After dragging in the model, we will unpack the prefab to be able to make structure changes. We need to move some objects to the interactables later, but for now we'll just align things.

<img alt="7 1-model_setup" src="https://github.com/user-attachments/assets/bf35ee94-007f-452b-be1a-daa6a418de2b" />

> [!IMPORTANT]
> Since we have a multi-part locomotive, it is important that we move all individual loco parts to match a common origin. In this case, it's easy to move the tender back to be behind the origin (the **model**, not the **prefab**), marked as the green line below, which we will use to align the locomotive later.
>
> <img alt="7 2-multi_part_warning" src="https://github.com/user-attachments/assets/5be6a964-38e3-48b0-a87c-29c8e469f25f" />
>
> This ensures the spawning will always happen correctly, instead of sometimes the tender spawning far away from the loco.

This is a good time to change any structural part of your model's hierarchy. So if you want to group parts by LOD or type, it should be done now.

Finally, we'll edit the AOShadow object so it matches our model.

<img alt="7 3-shadow" src="https://github.com/user-attachments/assets/f64b81b3-d978-4bfe-99c4-38a5a3858041" />

This is used for better looking shadows at higher quality settings of the game.

With this, we can now go into the next major step: aligning the actual functional parts with the model.

[`>> NEXT STEP >>`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-2.-Prefab-Basics)
# 1. Prefabs

With everything else done, we can now finalise our prefab. This is just ensuring everything is in the right place, and adding extra utility.

In our case, we'll add one of CCL's custom components, the `Keep Coupled Interior Loaded`, to the tender. This is because the locomotive's cab is quite small, and the tender has floor space, so a player might step outside the locomotive while driving. Normally this means the interior of the locomotive will despawn, which we don't want as the controls are still within range. Placing them in the external interactables would be excessive, so this component fixes that.

We also need to add the `Explosion Model Handler Proxy` to the locomotive. This will be what changes the model and/or materials for the loco. If you want to swap game objects, you'll need to create a prefab corresponding to that new object.

While that component works for the main prefab, the interior and interactables are quite different. Instead of a script that changes them, we instead have a prefab that is almost the same as the original, except with the materials applied. So we can quickly create a variant for both the interior and interactables, and assign the exploded material to all renderers. Don't forget to link these new prefabs in the livery.

# 2. Liveries

The base game locomotives all only have a single livery, but support paints, while the wagons have no paint support, but multiple liveries. Here, we will have both. Paint setup is more complex so we'll cover that in another section. For now, we just want 2 different liveries, with some slight model changes between them.

The first step is to create 2 prefab variants out of our existing prefab. This will let us keep a common base we can edit at anytime, which will propagate the changes to the liveries. This is done with both the tender and the loco.

<img alt="45-prefabs" src="https://github.com/user-attachments/assets/def5041e-2f8a-41a2-b9bb-399424db600b" />

In here, the base prefab includes all models, disabled. In the prefab variants, I have enabled the corresponding logo object. Now duplicate the original livery asset, and we edit them to each link to the new prefabs, and their names. The external interactables/interior is shared, so there is no need to duplicate those. Don't forget to link the 2nd livery in the cartype.

You should sort the files for each livery in separate folders, to prevent CCL's port linking to show a duplicated list of all ports.

### Trainsets

Now that we have the liveries, we need to setup the trainsets. These are what CCL uses to know which vehicles should be together, and is also used by other mods (like Loco Ownership) and the base game (teleporting the loco) for the same purpose. Since trainsets are livery based, we needed to make the separate liveries before we could fill them in.

# 3. Catalogue

The loco catalogue is quite simple, you just have to fill in the information for your loco. The catalogue asset is created through the context menu. You can check [the relevant wiki page](https://github.com/derail-valley-modding/custom-car-loader/wiki/Catalog-Page) for more information.

Once done, just link it in one of your liveries. Each livery can have 1 page, however it isn't really necessary to do so as the information should be the same on all.

# 4. Tutorial

Now, let's add the tutorial. You can use the default game tutorials, which will work on most locomotives. Diverting too much from the base game however will require using a custom tutorial. For a simple steam loco, we can just use the original tutorial. For this to work, ensure the loco is using the `Steam Tender Auto-Couple Mechanism Proxy`. All other coupling components will require a custom tutorial.

Tutorials will automatically skip any missing components, so you don't have to worry about that even when using base game ones. Do note that when using dummies, you might want to reposition those objects to ensure the tutorial doesn't point to a weird place.

[`<< PREVIOUS STEP <<`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-10.-Audio)
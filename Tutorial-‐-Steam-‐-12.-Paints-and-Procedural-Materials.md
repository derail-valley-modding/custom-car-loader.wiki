# 1. Paints

Adding paints is a rather lengthy process, as we must go through multiple materials, setting them all up, setting the paints themselves, and finally exporting with a much larger file size thanks to all the new textures.

The first step is adding a `Train Car Paint Proxy`. This is the main script for managing paint, and we'll need multiple of them. So firstly, on the main prefab, we'll add one for the exterior. For each material, we add a set (the button to add as a child will instead add the `Material Set` script to a separate object, rather than the same one). Then in each set, we link all the renderers that use that material and belong to the region we want to paint. All of these steps can be done automatically with the buttons on each component.

Once the first paint is setup, we add the 2nd one, this time targetting the interior. You might think it's weird having both in the regular prefab, but remember that it includes the `[interior LOD]`, which must match the interior paint.

Now that the main prefab is done, we do the same thing for the interior and interactables.

Finally, on the exploded versions, we *remove* the `Train Car Paint Proxy`s. If we don't, they will interfere with the exploded materials.

> [!IMPORTANT]
> If you have multiple liveries, and they have shared base paints, but different demo/new/other paints, you will need to create separate materials foor the base ones. If you don't, they will share the same material when painted.

### Paint Substitutions

Now, we can finally setup how paints are replaced. For each supported paint, we'll need to create a `Paint Substitutions` asset. I recommend starting with the one for the default paint (DVRT), since we can just copy this one for the rest. The default one also has a slightly different setup, in that the substitutions don't have a substitute.

<img alt="46 1-paint_dvrt" src="https://github.com/user-attachments/assets/32ec78f5-99ad-4b2f-b058-d66b0b63c84c" />

We can now duplicate this one and assign the substitute materials we want for each paint.

# 2. Procedural Materials

CCL has a utility that allows you to transform your materials into others, by combining them with features from the base game. This is what procedural materials are about. All we need is to create a `Procedural Materials` asset, link it in the pack, and assign the materials we want to change (usually exploded stuff or primers).

<img alt="46 2-procedural_materials" src="https://github.com/user-attachments/assets/a85f71ef-29e4-492b-9d0b-a0cb09737124" />

> [!IMPORTANT]
> For this to work, you need dummy textures assigned to the parts of the materials that will be changed. CCL provides some templates which you can duplicate and use safely.

[`<< PREVIOUS PAGE <<`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-11.-Prefab-Finalising,-Liveries,-Catalogue,-and-Tutorial)
## Interior Prefabs

Cab interiors are handled as a separate object from the main locomotive body. When constructing a cab, keep in mind that the cab prefabs are always instantiated at the (0,0,0) position relative to the main train car's transform. Since most cabs will need an offset, it is recommended to create an empty parent object at the origin, then add children offset to the correct position. Interiors are only loaded with locomotives (there must be a SimParams script on the main prefab). Once your interior is complete, make sure it is a prefab by dragging it into the Assets tab (it should turn blue) and then add the prefab as the Interior Prefab on the main TrainCarSetup script.

## Controls & Indicators
### Copied Controls
The easiest way to add cab components is by using the CopiedCabControl scripts. These do exactly what they say in the name: they create a copy of a base game control or indicator at transform where the script is attached.
## Interior Prefabs

Cab interiors are handled as a separate object from the main locomotive body. When constructing a cab, keep in mind that the cab prefabs are always instantiated at the (0,0,0) position relative to the main train car's transform. Since most cabs will need an offset, it is recommended to create an empty parent object at the origin, then add children offset to the correct position. Once your interior is complete, make sure it is a prefab by dragging it into the Assets tab (it should turn blue) and then set this new prefab as the Interior on the main TrainCarSetup script (in the main car prefab).

## Controls & Indicators
The various game scripts referenced below can be found inside CCL_GameScripts.dll, within the Assets/DVCustomCarLoader/Scripts/ folder. These scripts will also appear in the Add New Component > Scripts > CCL_GameScripts menu when editing a GameObject.

### Pre-Built Clusters
For quick setup, some pre-constructed dashboard prefabs are provided under Assets/DVCustomCarLoader/Prefabs/Cab. These include the brake system, throttle, and gauge cluster from the shunter, as well as the control stand and speedometer from the DE6.

### Copied Controls
The easiest way to add cab components is by using the CopiedCabControl scripts. These do exactly what they say in the name: they create a copy of a base game control or indicator at transform where the script is attached.

### Custom Levers
Created by applying the LeverSetup script to an empty pivot gameobject located at the pivot point. The actual moving part of the lever can then be added as children of the empty object, containing renderers etc.
Dummy coupler/buffer rigs are provided in the car template. These must stay at X=0.0 and Y=1.05 (to align with other cars), and then should be aligned to the ends of your model along the Z axis. Once aligned, you should delete the children under [coupler_rig_front] and [coupler_rig_rear], leaving just the parents. This will save file size when you export your car later, but it won't harm anything if you leave the dummy visual parts of the coupler rig in your model.

The coupler rigs *must* be part of your car prefab and *must* have the names [coupler_rig_front] and [coupler_rig_rear]. As usual, the "front" side of the model is in the +Z direction.

![Coupler Rig Alignment](https://foxden.cc/static/derail_valley/CCL/coupler_rig.png)
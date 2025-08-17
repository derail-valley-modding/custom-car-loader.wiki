# Car Structure Overview
* car_template
  * [[Buffer Stems]](https://github.com/derail-valley-modding/custom-car-loader/wiki/Couplers-&-Buffers)
  * [[coupler_rig_front]](https://github.com/derail-valley-modding/custom-car-loader/wiki/Couplers-&-Buffers)
  * [coupler_rig_rear]
  * [car plate anchor1]
  * [car plate anchor2]
  * [[colliders]](https://github.com/katycat5e/DVCustomCarLoader/wiki/Colliders)
  * [BogieF](https://github.com/derail-valley-modding/custom-car-loader/wiki/Bogies)
  * BogieR

# Resource Mass

Any resource in a `ResourceContainerProxy` component contributes to a car's total mass. The density of each resource is as follows:

| Fuel | Sand | Oil | Water | Coal | Electric Charge |
| :--: | :--: | :-: | :---: | :--: | :-------------: |
| 0.85 |  1.0 | 0.9 |   1.0 |  1.0 |               0 |

Anything else defaults to a value of one (`1.0`).

Total mass is the amount in the container multiplied by the density.

# Battery Voltage

You can find the minimum and maximum voltages used in DV based on the battery chemistry used:
| Chemistry | Min Voltage  | Max Voltage  |
| :-------: | :----------: | :----------: |
| Lead Acid | Cells * 1.94 | Cells * 2.15 |

# Gauges

## Track Gauge

Derail Valley tracks use standard gauge (1435mm). You can use mods to change it, but you'll still need to make your car's wheels match standard to work properly.

## Loading Gauge

Depending where you are on the map, the amount of space you have for a wagon changes, however there are still good limits to follow if you wish your custom cars to be compatible with most of the map. Below is a diagram with safe measurements.

![Loading gauge](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/d3054b8b-cad8-4333-8fcd-ebeccc4efb6f)

A car that is at most 3.7m wide and 5m tall will fit everywhere in the valley (except Sawmill, which has a height limit of 4.5m on one of its yards but that will be raised in the future).

Catenary will be at a height of 6m, so you should still strive to be below that value.

Tunnels have a height at the centre of 7m, however they are oval in shape. You should completely avoid the red area.

For width, 3.7m covers most track, including entering service sheds. 

> [!TIP]
> Most vanilla rolling stock has a max height of 4m and max width of 3.2m.

> [!WARNING]
> Custom car overhang can reduce the maximum width allowed in curves. This overhang increases the longer your custom car is.

# Icon

The car's icon must follow some specific sizes to fit. Below is a template with the correct dimensions, with wheels in place to match the standard length of a car.

![image](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/43c8af06-2b4b-4c0a-ae86-b6fa54d784b1)

Here's a palette of all colours used by DV.

![vehicle_icons_palette](https://github.com/user-attachments/assets/40f80d77-6051-4c5b-b95c-947b8e15de2c)

For Paint.NET users, you can import this file as a palette: [dv-vehicles.txt](https://github.com/user-attachments/files/20718774/dv-vehicles.txt)

# TextMeshPro

If you need to use TMP, you must use the same version Derail Valley uses: `2.2.0-preview3`.
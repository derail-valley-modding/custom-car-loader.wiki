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

# Damage Properties

The damage property values of base game rolling stock. All liveries are the same for each type unless stated. If something isn't here, it follows the defaults at the bottom of the table.

| Vehicle            | Max Health | Damage Res | Damage Mult | Fire Res | Fire Damage Mult | Tolerance | Ignore Damage |
| :----------------- | ---------: | ---------: | ----------: | -------: | ---------------: | --------: | :-----------: |
| DE2                |       5600 |       25   |           1 |     7.5  |                1 |     0.01  |           ❌ |
| DE6                |       8400 |       37.5 |           1 |    11.25 |                1 |     0.02  |           ❌ |
| DE6 Slug           |       5600 |       37.5 |           1 |    11.25 |                1 |     0.02  |           ❌ |
| DH4                |       5600 |       27.5 |           1 |    11.25 |                1 |     0.015 |           ❌ |
| DM3                |       7280 |       50   |           1 |    15    |                1 |     0.022 |           ❌ |
| S060               |      11200 |       37.5 |           1 |    37.5  |                1 |     0.04  |           ❌ |
| S282A              |      17920 |       37.5 |           1 |    37.5  |                1 |     0.04  |           ❌ |
| S282B              |       7280 |       37.5 |           1 |    37.5  |                1 |     0.04  |           ❌ |
| Handcar            |        280 |      125   |           1 |    15    |                1 |     0.1   |           ✔️ |
| - |
| Caboose            |       7280 |       50   |           1 |    15    |                1 |     0.022 |           ✔️ |
| Utility Flatbed    |       6720 |       25   |           1 |     7.5  |                1 |     0.02  |           ✔️ |
| - |
| Autorack           |       8400 |       22.5 |           1 |    30    |                1 |     0.05  |           ❌ |
| Boxcar             |       4480 |       22.5 |           1 |     6    |                1 |     0.02  |           ❌ |
| Boxcar (Military)  |       7840 |       25   |           1 |     7.5  |                1 |     0.02  |           ❌ |
| Covered Hopper     |       9520 |       35   |           1 |    16.5  |                1 |     0.06  |           ❌ |
| Flatbed            |       7840 |       50   |           1 |     9    |                1 |     0.05  |           ❌ |
| Flatbed (Stakes)   |       8400 |       50   |           1 |     9    |                1 |     0.05  |           ❌ |
| Flatbed (Military) |      11200 |       50   |           1 |     9    |                1 |     0.05  |           ❌ |
| Gondola            |       8960 |       35   |           1 |    16.5  |                1 |     0.06  |           ❌ |
| Hopper             |      10080 |       27.5 |           1 |    16.5  |                1 |     0.07  |           ❌ |
| Nuclear Flask      |      14000 |       37.5 |           1 |    30    |                1 |     0.08  |           ❌ |
| Passenger          |      14560 |       15   |           1 |     4.5  |                1 |     0.01  |           ❌ |
| Refrigerator       |       5040 |       25   |           1 |     9    |                1 |     0.014 |           ❌ |
| Stock              |       4480 |       22.5 |           1 |     6    |                1 |     0.02  |           ❌ |
| Tank (Gas)         |       9520 |       27.5 |           1 |     9    |                1 |     0.02  |           ❌ |
| Tank (Oil)         |       7280 |       27.5 |           1 |     9    |                1 |     0.02  |           ❌ |
| Tank (Chem)        |      11200 |       27.5 |           1 |    22.5  |                1 |     0.02  |           ❌ |
| Tank (Food)        |       7280 |       27.5 |           1 |     9    |                1 |     0.02  |           ❌ |
| - |
| DEFAULTS           |       8000 |       50   |           1 |     7.5  |                1 |     0.01  |           ❌ |

# HP and Prices

The prices and HP of the base game rolling stock. Only locomotives have HP values and prices. Body HP is in the previous section, as it is part of a different structure.

| Vehicle            | Wheel HP | Mechanical Powertrain HP | Electrical Powertrain HP |
| :----------------- | -------: | -----------------------: | -----------------------: |
| DE2                |     1000 |                     1000 |                     1000 |
| DE6                |     2000 |                     2500 |                     2000 |
| DE6 Slug           |     2000 |                        0 |                     2000 |
| DH4                |     1500 |                     1500 |                        0 |
| DM3                |     1500 |                     1500 |                        0 |
| DM1U               |     1500 |                     1500 |                        0 |
| S060               |     1000 |                     2500 |                        0 |
| S282A              |     2000 |                     2500 |                        0 |
| S282B              |     1000 |                        0 |                        0 |
| Microshunter       |     1000 |                        0 |                     1000 |
| Handcar            |        0 |                        0 |                        0 |

| Vehicle            | Body Price | Wheels Price | E. Powertrain Price | M. Powertrain Price |
| :----------------- | ---------: | -----------: | ------------------: | ------------------: |
| DE2                |      26000 |        22500 |               22000 |               18000 |
| DE6                |      48000 |        45000 |               50000 |               40000 |
| DE6 Slug           |      24000 |        45000 |               50000 |                   0 |
| DH4                |      51000 |        33750 |                   0 |               37000 |
| DM3                |      23000 |        33750 |                   0 |               28000 |
| DM1U               |      23000 |        33750 |                   0 |               28000 |
| S060               |      25000 |        28000 |                   0 |               20000 |
| S282A              |      38000 |        36000 |                   0 |               30000 |
| S282B              |      22000 |         7000 |                   0 |                   0 |
| Microshunter       |       6500 |         5625 |                5500 |                   0 |
| Handcar            |       4000 |            0 |                   0 |                   0 |
| - |
| Caboose            |      40000 |            0 |                   0 |                   0 |
| Utility Flatbed    |       3300 |            0 |                   0 |                   0 |
| - |
| Autorack           |      30000 |            0 |                   0 |                   0 |
| Boxcar             |      20000 |            0 |                   0 |                   0 |
| Boxcar (Military)  |      30000 |            0 |                   0 |                   0 |
| Covered Hopper     |      43000 |            0 |                   0 |                   0 |
| Flatbed            |      10000 |            0 |                   0 |                   0 |
| Flatbed (Stakes)   |      14000 |            0 |                   0 |                   0 |
| Flatbed (Military) |      20000 |            0 |                   0 |                   0 |
| Gondola            |      17000 |            0 |                   0 |                   0 |
| Hopper             |      30000 |            0 |                   0 |                   0 |
| Nuclear Flask      |      38000 |            0 |                   0 |                   0 |
| Passenger          |      60000 |            0 |                   0 |                   0 |
| Refrigerator       |      26000 |            0 |                   0 |                   0 |
| Stock              |      12000 |            0 |                   0 |                   0 |
| Tank (Gas)         |      40000 |            0 |                   0 |                   0 |
| Tank (Oil)         |      32000 |            0 |                   0 |                   0 |
| Tank (Chem)        |      45000 |            0 |                   0 |                   0 |
| Tank (Food)        |      25000 |            0 |                   0 |                   0 |

# Other Stats

| Vehicle      | Empty Mass | Bogie Suspension Mult | Rolling Resistance | Wheel Slide Friction | Wheelslip Friction | Braking Force Mult |
| :----------- | ---------: | --------------------: | -----------------: | -------------------: | -----------------: | -----------------: |
| DE2          |      37000 |                     1 |              0.002 |               0.2    |              0.2   |              1.(6) |
| DE6          |     119150 |                     1 |              0.002 |               0.23   |              0.23  |              1.(6) |
| DE6 Slug     |     125000 |                     1 |              0.002 |               0.23   |              0.23  |              1.(6) |
| DH4          |      74230 |                     1 |              0.002 |               0.23   |              0.23  |              1.(6) |
| DM3          |      50385 |                     1 |              0.002 |               0.18   |              0.277 |              1.(6) |
| DM1U         |      10000 |                     1 |              0.002 |               0.182  |              0.28  |              1     |
| S060         |      41000 |                     1 |              0.005 |               0.169  |              0.26  |              1.4   |
| S282A        |     111000 |                     1 |              0.005 |               0.156  |              0.24  |              1.4   |
| S282B        |      10000 |                     1 |              0.002 |               0.13   |              0.2   |              1.4   |
| Microshunter |      11600 |                     1 |              0.002 |               0.33   |              0.33  |              1.(6) |
| Handcar      |        250 |                     1 |              0.035 |               1.3    |              0.6   |              1.4   |
| DEFAULT      |          - |                     1 |              0.002 |               0.13   |              0.2   |              1     |

# Demonstrator Parts

| Locomotive | Order Cost | Installation Cost |  Mass |
| :--------- | ---------: | ----------------: | ----: |
| DE2        |      15000 |             10000 |  6000 |
| DE6        |      30000 |             10000 | 16000 |
| DH4        |      20000 |             10000 |  7000 |
| DM3        |      15000 |             10000 |  7000 |
| S060       |      15000 |             10000 |  6000 |
| S282       |      30000 |             10000 | 12000 |

# Battery Voltage

You can find the minimum and maximum voltages used in DV based on the battery chemistry used:
| Chemistry | Min Voltage  | Max Voltage  |
| :-------: | :----------: | :----------: |
| Lead Acid | Cells * 1.94 | Cells * 2.15 |

# Gauges

## Track Gauge

Derail Valley tracks use standard gauge (1435mm). You can use other gauges, but ensure you've checked "Use Custom Gauge", and specified the correct value. CCL will automatically add the Gauge mod to your requirements.

You can use the `Regaugeable Meshes` component to regauge meshes that aren't part of the bogies. Those in the bogies will be regauged automatically.

## Loading Gauge

Depending where you are on the map, the amount of space you have for a wagon changes, however there are still good limits to follow if you wish your custom cars to be compatible with most of the map. Below is a diagram with safe measurements.

![Loading gauge](https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/d3054b8b-cad8-4333-8fcd-ebeccc4efb6f)

A car that is at most 3.4m wide and 5m tall will fit everywhere in the valley (except Sawmill, which has a height limit of 4.5m on one of its yards but that will be raised in the future). The diagram has a value of 3.7m due to station platforms, however the addition of Oil Refinery reduced side clearances, so keep that station in mind.

Catenary will be at a height of 6m, so you should still strive to be below that value.

Tunnels have a height at the centre of 7m, however they are oval in shape. You should completely avoid the red area.

For width, 3.4m covers most track, including entering service sheds. 

> [!TIP]
> Most vanilla rolling stock has a max height of 4m and max width of 3.2m.

> [!WARNING]
> Custom car overhang can reduce the maximum width allowed in curves. This overhang increases the longer your custom car is.

# Icon

The car's icon must follow some specific sizes to fit. Below is a template with the correct dimensions, with wheels in place to match the standard length of a car.

![image](https://github.com/user-attachments/assets/f82340b8-e250-4d77-a163-5deb0adb110e)

Here's a palette of all colours used by DV.

![vehicle_icons_palette](https://github.com/user-attachments/assets/40f80d77-6051-4c5b-b95c-947b8e15de2c)

For Paint.NET users, you can import this file as a palette: [dv-vehicles.txt](https://github.com/user-attachments/files/20718774/dv-vehicles.txt)

# TextMeshPro

If you need to use TMP, you **MUST** use the same version Derail Valley uses: `2.2.0-preview3`.

# Modelling Software Tips

### Blender

When exporting to .fbx, to ensure no scale issues are present, be sure to change the transform setting "Apply Scalings" to `FBX All`.

For animations, do not use `Simplify`.

### 3dsMax

When exporting to .fbx, uncheck "Automatic" in the units dropdown, and select `Meters`.
# Simulation Parameters
Creating a custom engine requires two new scripts on the root of your train prefab, a SimParams component (eg. SimParamsDiesel) and a DamageConfig component. These scripts can be found in the CCL_GameScripts DLL, but the easier way to set up a locomotive is to use the template option on TrainCarSetup. To bring up the menu, right-click on your TrainCarSetup script and select the "Add Locomotive Parameters" option.

![Add Loco Parameters](https://foxden.cc/static/derail_valley/CCL/add_loco_params.png)

Select the desired base locomotive to copy from the dropdown and then click "Apply Template". This will add the SimParams and DamageConfig components to your car. There are a **lot** of configurable options on these scripts, so to provide a good starting point, there are buttons on each script which apply the DE6 and Shunter default values.

When exporting a custom locomotive, ensure that the underlying/base type you've selected matches the class of locomotive that you are creating. This is mainly important for diesel electric engines, since they expect MU connectors to be present on the couplers.

## SimParams Properties
### Base Loco Parameters (SimParamsBase)
| Property | Type | Notes | DE2 Default | DE6 Default | SH282 Default|
| :-- | :-: | :-- | :-: | :-: | :-: |
| Required License | enum | Used to determine the necessary license for this loco - not fully implemented | DE2 | DE6 | Steam |
| Max Speed | float | Top speed attainable through engine power | 120 | 120 | 120 |
| Sand Capacity | float | Max sand reservoir fill | 200 | 200 | 1200 |
| Sand Max Flow | float | Max kg/s to sanders | 5 | 5 | 40 |
| Traction Torque Multiplier | float | Maximum (starting) tractive effort (N) | 150,000 | 250,000 | 240,000 |
| Prevent Wheelslip | bool | Whether to simulate infinite friction with track | false | false | false |
| Friction Coefficient | float | Coefficient of friction between drivers and track | 0.25 | 0.25 | 0.25 |
| Sand Coefficient | float | Friction multiplier at 100% sand application | 1.5 | 1.5 | 1.5 |
| SlopeCoefficientMultiplier | float | Multiplier of track slope for adhesion calcs | 10 | 10 | 10 |
| Wheelslip To Friction Modifier | AnimationCurve | % of max adhesion per % wheelslip |

<!-- | Brake Power Curve | AnimationCurve | Force applied  |  -->

### Diesel Loco Params (SimParamsDiesel)
| Property | Type | Notes | DE2 Default | DE6 Default |
| :-- | :-: | :-- | :-: | :-: |
| Use Big Diesel Audio | bool | Whether to use DE6 sounds instead of DE2 | false | true |
| Throttle Up Rate | float | RPM increase rate | 2 | 2 |
| Throttle Down Rate | float | RPM decrease rate | 2 | 2 |
| Traction Torque Curve | AnimationCurve | Percent of max tractive effort available to drivers based on speed |
| Cold Engine Power Factor | float | Power multiplier when below Max Power Temp | 0.8 | 0.8 |
| Passive Temp Loss | float | Engine cooling per second | -4 | -5.5 |
| Has Forward Radiator | bool | Whether engine gains cooling from forward motion | true | false |
| Forward Movement Temp Loss | float | Extra cooling per second at max speed | -3 | 0 |
| Idle Temp Gain | float | Idle heating per second | 5 | 5 |
| Idle Max Temp | float | Idle running temperature | 52 | 52 |
| Temp Gain Per Rpm | float | Extra heating per second per %(RPM > idle) | 12 | 8 |
| Max Power Temp | float | Temperature where cold running penalty drops off | 75 | 75 |
| Fuel Capacity | float | Fuel tank max fill | 2000 | 6000 |
| Fuel Consumption Base | float | Base fuel use per second | 15 | 35 |
| Fuel Consumption Max | float | Fuel use multiplier at max RPM | 1 | 1 |
| Fuel Consumption Min | float | Fuel use multiplier at min RPM | 0.025 | 0.025 |
| Performance Drop Damage Level | float | Damage % where engine begins seizing up | 0.5 | 0.5 |
| Oil Capacity | float | Oil tank max fill | 100 | 500 |
| Oil Consumption Engine Rpm | float | Oil consumption per second at max RPM | 0.3 | 1.0 |
| Air Compressor Rate | float | Air production per second when running | 0.8 | 0.8 |
| Sand Valve Speed | float | Sand valve response speed | 10 | 10 |

### Steam Loco Params (SimParamsSteam)
| Property | Type | Notes | SH282 Default |
| :-- | :-: | :-- | :-: |
| Base Air Multiplier | float | Base air flow factor | 0.1 |
| Blower Air Multiplier | float | Blower air flow factor | 0.4 |
| Draft Air Multiplier | float | Exhaust draft flow factor | 0.5 |
| Max Burn Rate | float | Max fuel usage per second | 40 |
| Firebox Capacity | float | Max fuel you can fit in the firebox | 90 |
| Auto Fuel Max Per S | float | Max auto stoker fill rate (not fully tested) | 0 |
| Boiler Water Capacity L | float | Max boiler fill level | 20,000 |
| Boiler Max Pressure | float | Max boiler pressure | 24 |
| Vaporization Rate | float | Temperature to steam generation factor | 0.17 |
| Safety Valve Pressure | float | Safety valve release pressure | 20 |
| Injector Max Flow LPS | float | Maximum boiler water injection rate | 3,000 |
| Steam Pipe Multiplier | float | Flow rate of steam to the cylinders at max power | 20 |
| Fuel Type | enum | Whether engine uses coal or oil (oil not fully tested) | Coal |
| Is Tank Loco | bool | Whether engine uses a tender or internal tanks | false |
| Bunker Water Capacity | float | (Tank loco) Internal water capacity | 0 |
| Bunker Fuel Capacity | float | (Tank loco) Internal fuel capacity | 0 |
| Air Compressor Rate | float | Generation = (boiler pressure - reservoir pressure) * rate | 0.25 |

# Audio

When a car has a sim params script on it, the appropriate audio clips will be automatically added. Diesel-electric type engines will use Shunter audio by default; this can be changed to the DE6 audio by checking "Use Big Diesel Audio" on the SimParamsDiesel script.

To reposition the locations where certain clips are played, you can add a DieselAudioConfig or SteamAudioConfig script to your car root (These are under the CCL_GameScripts.Effects category).
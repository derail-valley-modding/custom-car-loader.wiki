# Simulation Parameters
Creating a custom engine requires two new scripts on the root of your train prefab, a SimParams component (eg. SimParamsDiesel) and a DamageConfig component. These scripts can be found in the CCL_GameScripts DLL, but the easier way to set up a locomotive is to use the template option on TrainCarSetup. To bring up the menu, right-click on your TrainCarSetup script and select the "Add Locomotive Parameters" option.

![Add Loco Parameters](https://foxden.cc/static/derail_valley/CCL/add_loco_params.png)

Select the desired base locomotive to copy from the dropdown and then click "Apply Template". This will add the SimParams and DamageConfig components to your car. There are a **lot** of configurable options on these scripts, so to provide a good starting point, there are buttons on each script which apply the DE6 and Shunter default values.

When exporting a custom locomotive, ensure that the underlying/base type you've selected matches the class of locomotive that you are creating. This is mainly important for diesel electric engines, since they expect MU connectors to be present on the couplers.

## SimParams Properties
### Base Loco Parameters (SimParamsBase)
| Property | Type | Notes |
| :-- | :-: | :-- |
| Required License | enum | Used to determine the necessary license for this loco - not fully implemented |
| Max Speed | float | Top speed attainable through engine power |
| Sand Capacity | float | Max sand reservoir fill |
| Sand Max Flow | float | Max kg/s to sanders |
| Traction Torque Curve | AnimationCurve | Percent of max tractive effort available to drivers based on speed |
| Traction Torque Multiplier | float | Maximum applied tractive effort - not the real physical value |
| Prevent Wheelslip | bool | Whether to simulate infinite friction with track |
| Friction Coefficient | float | Coefficient of friction between drivers and track |
| Sand Coefficient | float | Friction multiplier at 100% sand application |
| Wheelslip To Friction Modifier | AnimationCurve | % of max adhesion per % wheelslip |

<!-- | Sand Valve Speed | float |  | | Brake Power Curve | AnimationCurve | Force applied  | | SlopeCoefficientMultiplier | float |  | -->

### Diesel Loco Params (SimParamsDiesel)
(Under Construction)

# Audio

Diesel-electric type engines will use Shunter audio by default; this can be changed to the DE6 audio by checking "Use Big Diesel Audio" on the SimParamsDiesel script.
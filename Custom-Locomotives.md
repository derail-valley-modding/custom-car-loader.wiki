Currently, only diesel-electric locomotives are supported by CCL. Creating a custom engine requires two new scripts on the root of your train prefab, a SimParams component (eg. SimParamsDiesel) and a DamageConfig component. These scripts can be found in the CCL_GameScripts DLL, but the easier way to set up a locomotive is to use the template option on TrainCarSetup. To bring up the menu, right-click on your TrainCarSetup script and select the "Add Locomotive Parameters" option.

![Add Loco Parameters](https://foxden.cc/static/derail_valley/CCL/add_loco_params.png)

Select the desired base locomotive to copy from the dropdown and then click "Apply Template". This will add the SimParams and DamageConfig components to your car. There are a **lot** of configurable options on these scripts, so to provide a good starting point, there are buttons on each script which apply the DE6 and Shunter default values.

When exporting a custom locomotive, ensure that the underlying/base type you've selected matches the class of locomotive that you are creating. This is mainly important for diesel electric engines, since they expect MU connectors to be present on the couplers.

## Audio

Diesel-electric type engines will use Shunter audio by default; this can be changed to the DE6 audio by checking "Use Big Diesel Audio" on the SimParamsDiesel script.
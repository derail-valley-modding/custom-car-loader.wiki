**This page applies to v1.5+**

# Rolling Stock Cargo Models
The simplest case for job-enabled rolling stock is to set the Cargo Class to one of the built-in classes. However, using this method, you won't be able to change the default cargo models that are placed on the car when loaded, or change the types of cargo that can be carried. The solution to this is to set Cargo Class to Custom and to add one or more Cargo Model Setup scripts to the car root.

![Cargo Model Setup Scripts](https://foxden.cc/static/derail_valley/CCL/cargo_models.png)

On the car pictured above, we've added support for two cargo types for this car. The top cargo references a custom cargo type named "TestCargo" - see below for how to create custom cargo types. It is set up to spawn a custom model for this load, in this case the object "cans_load" from the scene. Cargo models are spawned at the position of the car's [interior] child or at the origin if no interior is set. Your cargo model objects should *not* be parented to your car model, they must be separate objects. The lower cargo setup uses the base game cargo Chickens with the base game cargo prefab C_FlatcarSteelRolls. If you set up a cargo type with no Model and no Base Model, then when that cargo is loaded onto the car, there will be no additional visual effect (other than the info plates). This is similar to how the default boxcars work.

## Available Base Game Cargo Models
<details>
<summary>(Click to expand)</summary>
<ul>
<li><details>
<summary>Hopper</summary>
<ul>
<li>C_HopperCoal</li>
<li>C_HopperIronOre</li>
<li>C_HopperWheat</li>
<li>C_HopperCorn</li>
</ul>
</details></li>
<li><details><summary>Gondola</summary>C_GondolaScrapMetal</details></li>
<li><details>
<summary>Flatcar</summary>
<ul>
<li>C_FlatcarWoodBoards02</li>
<li>C_FlatcarWoodPlywood</li>
<li>C_FlatcarSteelRolls</li>
<li>C_FlatcarSteelBillets01</li>
<li>C_FlatcarSteelSheets</li>
<li>C_FlatcarSteelBentPlates</li>
<li>C_FlatcarSteelRails</li>
<li>C_FlatcarFarmTractor</li>
<li>C_FlatcarExcavatorNew</li>
<li>C_FlatcarISOTankYellow2_Explosive</li>
<li>C_FlatcarISOTankYellow2_Oxydizing</li>
<li>C_FlatcarISOTankYellow2_Asphyxiating</li>
<li>C_FlatcarISOTankYellow2_Asphyxiating</li>
<li>C_FlatcarStakesLogs</li>
<li>C_FlatcarPipes01</li>
<li>C_FlatcarPipes02</li>
<li>C_FlatcarPipes03</li>
<li>C_FlatcarPipes04</li>
<li>C_FlatcarPipes05</li>
<li><details>
<summary>Flatcar shipping containers</summary>
<ul>
<li>C_FlatcarContainerIskar</li>
<li>C_FlatcarContainerKrugmann</li>
<li>C_FlatcarContainerAAG</li>
<li>C_FlatcarContainerWhite</li>
<li>C_FlatcarContainerNovae</li>
<li>C_FlatcarContainerNovaeOld</li>
<li>C_FlatcarContainerTraeg</li>
<li>C_FlatcarContainerRed</li>
<li>C_FlatcarContainerIskar</li>
<li>C_FlatcarContainerBrohm</li>
<li>C_FlatcarContainerRed</li>
<li>C_FlatcarContainerAAG</li>
<li>C_FlatcarContainerWhite</li>
<li>C_FlatcarContainerNovae</li>
<li>C_FlatcarContainerNovaeOld</li>
<li>C_FlatcarContainerTraeg</li>
<li>C_FlatcarContainerRed</li>
<li>C_FlatcarContainerIskar</li>
<li>C_FlatcarContainerSperex</li>
<li>C_FlatcarContainerGoorsk</li>
<li>C_FlatcarContainerObco</li>
<li>C_FlatcarContainerNeoGamma</li>
<li>C_FlatcarContainerNovae</li>
<li>C_FlatcarContainerNovaeOld</li>
<li>C_FlatcarContainerTraeg</li>
<li>C_FlatcarContainerRed</li>
<li>C_FlatcarContainerSunOmni</li>
<li>C_FlatcarContainerWhite</li>
<li>C_FlatcarContainerSunOmniAC</li>
<li>C_FlatcarContainerWhiteAC</li>
<li>C_FlatcarContainerSunOmniAC</li>
<li>C_FlatcarContainerWhiteAC</li>
<li>C_FlatcarContainerSunOmni</li>
<li>C_FlatcarContainerWhite</li>
<li>C_FlatcarContainerSunOmni</li>
<li>C_FlatcarContainerWhite</li>
<li>C_FlatcarContainerChemlekAC</li>
<li>C_FlatcarContainerWhiteAC</li>
<li>C_FlatcarContainerOrange3a2</li>
<li>C_FlatcarContainerSunOmni</li>
<li>C_FlatcarContainerSunOmniAC</li>
<li>C_FlatcarContainerWhite</li>
<li>C_FlatcarContainerWhiteAC</li>
<li>C_FlatcarContainerIskar</li>
<li>C_FlatcarContainerKrugmann</li>
<li>C_FlatcarContainerBrohm</li>
<li>C_FlatcarContainerRed</li>
<li>C_FlatcarContainerAAG</li>
<li>C_FlatcarContainerWhite</li>
<li>C_FlatcarContainerSperex</li>
<li>C_FlatcarContainerNovae</li>
<li>C_FlatcarContainerNovaeOld</li>
<li>C_FlatcarContainerTraeg</li>
<li>C_FlatcarContainerRed</li>
<li>C_FlatcarContainerGoorsk</li>
<li>C_FlatcarContainerObco</li>
<li>C_FlatcarContainerNeoGamma</li>
<li>C_FlatcarContainerChemlekAC</li>
</ul>
</details></li>
</ul>
</details></li>
<li><details>
<summary>Autorack</summary>
<ul>
<li>C_AutorackCarsLocal1</li>
<li>C_AutorackCarsLocal2</li>
<li>C_AutorackCarsLocal3</li>
<li>C_AutorackCarsLocal4</li>
<li>C_AutorackCarsLocal1</li>
<li>C_AutorackCarsLocal2</li>
<li>C_AutorackCarsLocal3</li>
<li>C_AutorackCarsLocal4</li>
</ul>
</details></li>
<li><details><summary>Nuclear Flask</summary>C_NuclearFlaskContainer</details></li>
<li><details>
<summary>Tanker Placards</summary>
<ul>
<li>C_CarTank_Flammable</li>
<li>C_CarTank_Flammable</li>
<li>C_CarTank_Explosive</li>
<li>C_CarTank_Toxic_Corrosive</li>
<li>C_CarTank_Corrosive</li>
<li>C_CarTank_Explosive</li>
<li>C_CarTank_Explosive</li>
</ul>
</details></li>
<li><details><summary>Miltary Boxcar</summary>C_CarBoxcarMilitary_Explosive</details></li>
<li><details>
<summary>Military Flatcar</summary>
<ul>
<li>C_FlatcarContainerMilitary4_1</li>
<li>C_FlatcarTankMilitary</li>
<li>C_FlatcarTruckMilitary</li>
<li>C_FlatcarContainerMilitary1</li>
<li>C_FlatcarContainerMilitary2</li>
<li>C_FlatcarContainerMilitary3</li>
<li>C_FlatcarContainerMilitary3_2</li>
<li>C_FlatcarContainerMilitary3a</li>
<li>C_FlatcarContainerMilitary3a_2</li>
</ul>
</details></li>
</ul>
</details>

# Custom Cargo Types
Creating a pack of custom cargo is similar to creating a train car. However, custom cargo definitions are purely code based and thus don't appear in scenes, only in your project assets. To create a new pack, right click in the project assets panel and select Create -> CCL -> Custom Cargo Pack. This will create a cargo asset in the current folder which you can rename as you wish. Select the new asset to bring it up in the Inspector window.

![Custom Cargo Pack Inspector](https://foxden.cc/static/derail_valley/CCL/custom_cargo.png)

Once all the parameters are set as you wish, click the Export button to bring up the folder selection window. Navigate to the DVCustomCarLoader mod folder, open the Cargo folder, and create or select a folder to hold your cargo pack. The exporter will write a cargo.json file to the selected folder, and the cargo will then be usable in game with custom cars (currently not available for base game cars).
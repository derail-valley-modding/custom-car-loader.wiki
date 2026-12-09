CCL provides some console commands for certain functionality.

### `CCL.AllLoadedTypes [l|liveries]`

* Prints all custom car types added by CCL, optionally with liveries.

### `CCL.Failures`

* Opens the failures window.

### `CCL.AddPortPlotter [<id>]`

* Adds or gets a SimPortPlotter to the vehicle with the provided ID or, if no ID is provided, the last used locomotive.

### `CCL.AddDataRecorder [<id>]`

* Adds or gets a SimDataRecorder to the vehicle with the provided ID or, if no ID is provided, the last used locomotive.

### `CCL.Trainset [<id>]`

* Prints the trainset of the vehicle with the provided ID or, if no ID is provided, the current vehicle.

### `CCL.SpawnChance <station id> [<livery id>] [L|T]`

* Prints the spawn chance of a vehicle at a station. Do note the command takes in a livery, not a type.
* If only the station ID is provided, the spawn chances of everything in the station will be shown.
* The station ID can be replaced with `ALL` to show spawn chances at all station for the livery.
* The last parameter will sort chances by livery chance (`L`) or by type chance (`T`). By default, the results are sorted alphabetically.
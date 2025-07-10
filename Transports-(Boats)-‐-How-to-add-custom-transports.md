To add custom boats in WoW 3.3.5 for Trinity you need 2 components
- Server core db changes
- Client changes

The Server db changes are relatively small and driven by the database only. What you need
* A custom gameobject template with type id 15 (this is the boat). Clone an existing boat like 176310 and change the entry to a custom one, data0 and data6. data0 is the id for the TaxiPath.dbc (see client dbc) while data6 is the id of the map of the transport in Map.dbc
* A related gameobject template addon record. Just clone from existing boat and change the entry
* A transports record. Increase the guid there and link your newly created gameobject template entry. The name is optional but good to have one.

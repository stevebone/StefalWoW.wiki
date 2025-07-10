To add custom boats in WoW 3.3.5 for Trinity you need 2 components
- Server core db changes
- Client changes

The Server db changes are relatively small and driven by the database only. What you need:
* A custom gameobject template with type id 15 (this is the boat). Clone an existing boat like 176310 and change the entry to a custom one, data0 and data6. data0 is the id for the TaxiPath.dbc (see client dbc) while data6 is the id of the map of the transport in Map.dbc
* A related gameobject template addon record. Just clone from existing boat and change the entry
* A transports record. Increase the guid there and link your newly created gameobject template entry. The name is optional but good to have one.

The client changes are somewhat more complex and time consuming but still doable. What you need:
* A new record in the Map.dbc - for the transport gameobject template
* A new record in MapDifficulty.dbc - for the new map added
* 2 new records in TaxiNode.dbc - for the port locations - no coordinates needed for boats.
* A new record in TaxiPath.dbc - links the 2 port locations defined in TaxiNode.dbc
* Dozen records in TaxiNodePath.dbc which defines the boat movement points - they happen in succession.
* (Optional) Editing some map *.adt files if you want to add/edit piers

Important Notes:
* The boat will have strange movements between nodes if the nodes are not following a "smooth" path. Sudden turns can make the transport disappear.
* In some map tiles if the distance between 2 points is too large the boat will disappear.
* If a map tile is corrupt, broken and the .gps coordinates return the same location everywhere when moving on that tile then the transport will disappear when reaching the tile. Check the map adt.
* To position the boat nicely with a pier make sure to add a previous node with the same orientation/direction either on the X range or Y range depending on the location.
* Goes without saying but after editing ADTs you may need to regenerate the server maps.
# timer-map


**`OnTimerZoneEnter(int client, ZoneType zone_type, int zone_number, bool max_velocity);`**
 * Called when a player enters zone.

 * param client		    Client Index of event activator.
 * param zone_type		    Zone type [-1 - invalid, 0 - stage, 1 - bonus, 2 - extra].
 * param zone_number		Zone number value.
 * param max_velocity		Is max velocity enabled.
#  
 forward OnTimerZoneEnter(int client, ZoneType zone_type, int zone_number, bool max_velocity);

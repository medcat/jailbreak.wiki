### Jailbreak First Day Freeday
> - File: `jailbreak_firstday`
> - Included by default: **yes**
> - ConVars: none
> - Commands: none

This just forces the first round on a new map to be a freeday for all.

### Jailbreak Map Integration
> - File: `jailbreak_map`
> - Included by default: **yes**
> - ConVars: none
> - Commands: `sm_jailbreak_warden_opencells`, `sm_jailbreak_warden_closecells`

This adds map integrations for popular maps.  This allows opening and
closing of cells from the warden menu, opening of cells on Freedays for
All, and clearing out pesky, unwanted entities (or sending them
inputs).

#### Command `sm_jailbreak_warden_opencells`
> - Aliases: `sm_warden_opencells`, `sm_open`
> - Admin Override: `sm_jailbreak_warden_opencells`, default: Kick

Run by the warden.  Open the cell doors on the map, if the map and
plugin support it.

#### Command `sm_jailbreak_warden_closecells`
> - Aliases: `sm_warden_closecells`, `sm_close`
> - Admin Override: `sm_jailbreak_warden_closecells`, default: Kick

Run by the warden.  Closes the cell doors on the map, if the map and
plugin support it.

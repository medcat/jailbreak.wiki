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
> - Syntax: `sm_jailbreak_warden_opencells`

Run by the warden.  Open the cell doors on the map, if the map and
plugin support it.

#### Command `sm_jailbreak_warden_closecells`
> - Aliases: `sm_warden_closecells`, `sm_close`
> - Admin Override: `sm_jailbreak_warden_closecells`, default: Kick
> - Syntax: `sm_jailbreak_warden_closecells`

Run by the warden.  Closes the cell doors on the map, if the map and
plugin support it.

### Jailbreak Team Bans
> - File: `jailbreak_teambans`
> - Included by default: **yes**
> - ConVars: none
> - Commands: `sm_teamban`, `sm_unteamban`

This adds teambanning to jailbreak.  This is mostly standalone, save for a
few naming references to the core jailbreak plugin.  This runs on a timer for
teambanned players, in which they must spend a certain amount of time alive
before they are allowed back on the Guard team.  If no time is given, it
defaults to an infinite amount of time.

#### Command `sm_teamban`
> - Aliases: none
> - Admin Override: `sm_teamban`, default: Ban
> - Syntax: `sm_teamban <clients> <reason> [time]`

Team bans the given clients for the given reason, for an optional amount of
time.  The time is measured in seconds; if no time is given, the time defaults
to an infinite amount of time (`-1`).

#### Command `sm_unteamban`
> - Aliases: none
> - Admin Override: `sm_unteamban`, default: Unban
> - Syntax: `sm_unteamban <clients>`

Un-team bans the given clients.  If they are not teambanned, they are ignored.

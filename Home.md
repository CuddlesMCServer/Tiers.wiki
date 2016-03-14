## Installation Guide ##
1 - Download and install [Lukkit](http://dev.bukkit.org/bukkit-plugins/lualukkit/files/12-lukkit-v1-0-alpha5b/). (Compatible with all versions 1.7 and onwards)
2 - Download and install either the [Bukkit](http://dev.bukkit.org/bukkit-plugins/permissionsex/) or [Spigot](https://hub.spigotmc.org/jenkins/job/PermissionsEx/) version of PermissionsEx. This plugin is not yet compatible with other permissions plugins.
3. Download the file Duty.zip from the Releases page
4. Move the compressed folder into the directory `/plugins/Lukkit`
5. Decompress the folder, and type `/lukkit reload` in the console. 
6. Edit the file `/plugins/Lukkit/Duty/config.yml` to customise the plugin

## User Commands ##
* Items in {curly} brackets are required.
* Items in [square] brackets are optional.

### List a player's sets ###
`tier list [username]`

List all tier sets owned by [username]. Defaults to yourself if [username] is left blank.

### Show set information ###
`tier info {set} [username]`

Show more information on a set, including player name, UUID, tier level, and members.

### Add players to your set ###
`tier edit {set} {slot} {username}`

Adds the user specified to the slot of the stated set, assuming:
* The slot exists and is vacant
* The target player has either no tier or a lower tier than the set
* The target player is currently online. (This avoids mistyping names)

## Admin Command Usage ##
This section is for the staff members of the server, if you want them to be able to manage tier sets. All commands on this page require the permission: `tier.command.admin` (v2.0 to latest version)

### Create new tier sets ###
`tieradmin create {username} {tier} [slots]`

Creates a new tier set for the owner with name {username}, rank of {tier}, and the number of slots specified in the config.yml file. The amount of slots can be overriden by an integer above 0 in [slots].

### Upgrade, downgrade or invalidate sets ###
`tieradmin tier {username} {id} {tier}`

Sets the tier level of the specified tier set to {tier}. If {tier} is 0, then this will essentially remove the rank from the players. 

### Force add members or clear slots ###
`tieradmin edit {username} {id} {slot} ({target} | clear)`

Basically runs /tier edit as the player specified. Can be set to offline players however, and cleared as required.
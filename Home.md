== User Command Usage ==
* Items in {curly} brackets are required.
* Items in [square] brackets are optional.

> `tier list [username]`
> List all tier sets owned by [username]. Defaults to yourself if [username] is left blank.
> 
> `tier info {set} [username]`
> Show more information on a set, including player name, UUID, tier level, and members.
> 
> `tier edit {set} {slot} {username}`
> Adds the user specified to the slot of the stated set, assuming:
>> The slot exists and is vacant
>> The target player has either no tier or a lower tier than the set
>> The target player is currently online. (This avoids mistyping names)

== Admin Command Usage ==
This section is for the staff members of the server, if you want them to be able to manage tier sets.
All commands on this page require the permission: `tier.command.admin` (v2.0 and above)

> `tieradmin create {username} {tier} [slots]`
> Creates a new tier set for the owner with name {username}, rank of {tier}, and the number of slots specified in the config.yml file. The amount of slots can be overriden by an integer above 0 in [slots].
> 
> `tieradmin tier {username} {id} {tier}`
> Sets the tier level of the specified tier set to {tier}. If {tier} is 0, then this will essentially remove the rank from the players. 
> 
> `tieradmin edit {username} {id} {slot} ({target} | clear)`
> Basically runs /tier edit as the player specified. Can be set to offline players however, and cleared as required.

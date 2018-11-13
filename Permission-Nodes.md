**NOTES:**

*   Permissions support with GroupManager 1.0 a5, permissions that GroupManager emulates, PermissionsEx, bPermissions, Vault, Bukkit permissions or any permissions that are compatible with Bukkit permission system.
*   A Permissions plugin is not a requirement. If no permissions available plugin defaults to Server OPs mode.
*   Ops will override any permissions plugin *(after AutoSort Version 0.8.3)*

Base Permissions

Create

autosort.use \- ***Ability to create Sort Chests***

autosort.use.withdraw \- ***Ability to create WIthdraw Chests***

autosort.create.public \- ***Ability to create Public Network***

Command Permissions

autosort.autosort \- ***Ability to use Command*** /autosort & /autosortall

autosort.use.withdrawcommand \- ***Ability to use Command*** /aswithdraw

autosort.reload \- ***Ability to use Command*** /reload

autosort.addasgroup \- ***Ability to use Command*** /addasgroup

autosort.modasgroup \- ***Ability to use Command*** /modasgroup

autosort.delasgroup \- ***Ability to use Command*** /delasgroup

autosort.ascleanup \- ***Ability to use Command*** /ascleanup

autosort.remnet \- ***Ability to use Command*** /asremnet

autosort.addtonet \- ***Ability to use Command*** /addtonet

autosort.remfromnet \- ***Ability to use Command*** /remfromnet

autosort.listasgroups \- ***Ability to use Command*** /listasgroups

autosort.listasmembers \- ***Ability to use Command*** /listasmembers

Admin Permission

autosort.override \- ***Admin permission with following effects:***

*   Allows admin to access any network (deposit/withdraw)
*   Allows admin to add members to any network
*   Allows admin to remove any network
*   Allows admin to delete any network block
*   Changes the following command:
    *   /addtonet \[netOwnerName\] \[netName\] \[members\]
    *   /remfromnet \[netOwnerName\] \[netName\] \[members\]

Misc Nodes

autosort.ignoreproximity \- ***Grants permission to ignore proximity rules***

Super Nodes

autosort.\* \- ***Super node for all other nodes***

autosort.create \- ***Super node for*** autosort.use & autosort.use.withdraw

autosort.addasgroup \- ***Super node for*** autosort.modasgroup & autosort.delasgroup

autosort.common \- ***Super node for*** autosort.use & autosort.create & autosort.addtonet & autosort.autosort & autosort.remfromnet & autosort.listasgroups
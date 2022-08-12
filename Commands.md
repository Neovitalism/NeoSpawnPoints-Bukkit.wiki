
| Command | Permission | Description |
| --- | --- | --- |
| `/setspawn [SpawnName] <Priority>` | neospawnpoints.setspawn | Sets or overwrites a spawn point at the location you're standing at. Priority defaults to 0 if not included. |
| `/delspawn [SpawnName]` | neospawnpoints.delspawn | Deletes an existing spawn point. |
| `/nsp reload` | neospawnpoints.reload | Reloads the plugin. |
| `/spawn` | neospawnpoints.spawn | Teleports you to the highest priority spawn point that you have permission for. If multiple spawn points are the highest priority, it will randomly select one of them. |
| `/spawn [player]` | neospawnpoints.spawn.other | Teleports the specified player to the highest priority spawn point that they have permission for. If multiple spawn points are the highest priority, it will randomly select one of them. |
| `/spawn [player] <SpawnName>` | neospawnpoints.spawn.other | Teleports the specified player to the specified spawn. |



Note: if a player does not have `neospawnpoints.spawn.other` all arguments are completely ignored. 
You require both `neospawnpoints.spawn` and `neospawnpoints.spawn.other` to use other permission commands.
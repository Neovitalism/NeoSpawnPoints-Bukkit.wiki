```yaml
Prefix: 'DEFAULT'
# This is the prefix shown to players in the messages below. Supports hex and colour codes.
# "DEFAULT" shows them the NeoSpawnPoints prefix. 
# Set any message as an empty string to disable.

Teleported-Message: '&aTeleported to x:{x} y:{y} z:{z} in world {world}!'
# The message players receive when they use /spawn successfully. Set as an empty string to disable.

No-Spawn-Message: '&cYou have no active spawn point!'
# The message players receive when they do not have a spawn to teleport to. Set as an empty string to disable.

No-Spawn-Message-Admin: '&c{player} has no specific spawn point!'
# The message the player that executed the command receives when the player specified does not have a spawn.

Force-Spawn-Message-Admin: '&aYou sent {player} to their spawn!'
# The message the player that executed the command receives when they successfully send the player specified to their spawn.

Force-Specific-Spawn-Admin: '&aYou sent {player} to the spawn point: {spawn}'
# The message the player that executed the command receives when they successfully send the player specified to a specific spawn.

Force-Spawn-Message-Player: '&aYou have been sent to spawn!'
# The message that the player forcefully sent to spawn receives when they are sent to their spawn.

Force-Specific-Spawn-Player: '&aYou have been sent to {spawn}!'
# The message that the player forcefully sent to spawn receives when they are sent to a specific spawn.

Show-Forced-Spawn-Message-Player: true
# Whether or not 'Force-Spawn-Message-Player' and `Force-Specific-Spawn-Player` actually get sent to the player that is forcefully teleported.

Spawn-On-First-Join: false
# Whether or not players are teleported to a spawn on first join.

First-Join-Spawn: ''
# What spawn players will teleport to on first join.

Spawn-No-Respawn: true
# Whether or not players get teleported to their spawn when they die and have no other spawn point. 
# This may interfere with some plugins similar features, like setting /home to their spawnpoint. Let me know if it does.

Force-Spawn-On-Join: false
# Whether or not the player will be teleported to their spawn every time they join the server.

SpawnPoints:
# The spawn points that exist, stored by /setspawn.
# Below is not included. It's just an example.

  ExampleSpawn: 
  # The name of the spawn point. Permission for each spawn is neospawnpoints.spawnname (In this case: neospawnpoints.examplespawn)

    location: x:0.0,y:0.0,z:0.0,yaw:0.0,pitch:0.0,world:b919ef21-d728-480a-b747-77da58253cfd
    # The location of the spawn point, stored by the plugin. No numbers are formatted, so you may want to clean them up manually.

    priority: 0
    # The priority of the spawn point. A player will always teleport to their highest priority spawn point. 
    # If multiple spawn points share the player's highest priority, the plugin will randomize which one they teleport to.
```
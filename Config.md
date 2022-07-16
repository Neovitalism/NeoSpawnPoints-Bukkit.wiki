```yaml
Prefix: 'DEFAULT'
# This is the prefix shown to players in the messages below. Supports hex and colour codes.
# "DEFAULT" shows them the NeoSpawnPoints prefix. 
# All Admin commands will still show the NSP Prefix. Set as an empty string to disable.

Teleported-Message: '&aTeleported to x:{x} y:{y} z:{z} in world {world}!'
# The message players receive when they use /spawn successfully. Set as an empty string to disable.

No-Spawn-Message: '&cYou have no active spawn point!'
# The message players receive when they do not have a spawn to teleport to. Set as an empty string to disable.

Spawn-On-First-Join: false
# Whether or not players are teleported to a spawn on first join.

First-Join-Spawn: ''
# What spawn players will teleport to on first join.

SpawnPoints:
# The spawn points that exist, stored by /setspawn.
# Below is not included. It's just an example.

  ExampleSpawn: 
  # The name of the spawn point. Permission for each spawn is neospawnpoints.spawnname. (In this case: neospawnpoints.examplespawn)

    location: x:0.0,y:0.0,z:0.0,yaw:0.0,pitch:0.0,world:b919ef21-d728-480a-b747-77da58253cfd
    # The location of the spawn point, stored by the plugin. No numbers are formatted, so you may want to clean them up manually.

    priority: 0
    # The priority of the spawn point. A player will always teleport to their highest priority spawn point. 
    # If multiple spawn points share the player's highest priority, the plugin will randomize which one they teleport to.
```
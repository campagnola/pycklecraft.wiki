This is how to use pycklecraft.

[[Python basics]]

# Basics

## Get a connection

```python
import sys
import pycklecraft

p = pycklecraft.PicklecraftClient('flarion.local', verbose=True)
```

## Place a block

To place a glass block at x,y,z of 200, 300, -500:

```python
p.place_block('glass', [200, 300, -500])
```

the 'type' will be one of [Block Types](https://minecraft-ids.grahamedgecombe.com/) (look at the names that start with "minecraft:")

## Place many blocks

To fill all the space from one point to another with water:

```python
p.place_blocks('water', [200, 300, -500], [300, 100, -600])
```

## Place blocks in a line

Given a position and rotation, you can place a line of blocks:

```
p.place_blocks_in_line('iron_ore', [100, 200, 300], 194.55, 5)
```

To place 20 blocks in the direction a player is looking:

```
p.place_blocks_in_line('iron_ore', player.position, player.rotation[1], 20)
```

## Get all players

```python
players = p.players
```

## Get specific player

```python
player = p.player('jeremylightsmith')

player.data
=> {"rotation"=>[-4.4999704, -351.89972], "name"=>"jeremylightsmith", "id"=>1121, "position"=>[100.50084227348208, 68.0, -128.58622119695713]}
```

To get position information for that player:

```
player.position
=> [100.50084227348208, 68.0, -128.58622119695713]

player.x
=> 100

player.y
=> 68

player.z
=> -128
```

## Get nearby entities

To get entities within 20 blocks of the player with name 'jeremylightsmith',

```python
entities = p.nearby_entities('jeremylightsmith', 20)

=> [
  {"rotation"=>[0.0, 144.65784], "name"=>"Skeleton", "id"=>1547, "position"=>[102.94159925548978, 52.0, -116.88061295634945]}, 
  {"rotation"=>[0.0, 269.92163], "name"=>"Zombie", "id"=>1417, "position"=>[112.88471024118915, 71.0, -126.49907592295955]}
]
```

## Set day time

Set time of day with:

```
p.set_day_time('day')
```

Valid values are: day, night, noon, midnight

## Get blocks

Get a list of all blocks between points:

```python
p.get_blocks([100, 150, 100], [110, 150, 120])
=> [
 {'type': 'minecraft:dirt'},
 {'type': 'minecraft:grass_block', 'properties': {'snowy': 'false'}},
 {'type': 'minecraft:air'},
 {'type': 'minecraft:dirt'},
 {'type': 'minecraft:diamond_block'},
 ...
]
```

## Lift boot

If you are playing with the "boot" enabled, you won't be able to kill mobs, break blocks, or pickup items. You can lift this "boot" for 30 seconds by calling:

```
p.lift_boot()
```

## Listen for a command

```
def on_command(cmd):
    print("CMD:", cmd)

p.set_on_command(on_command)
```

This would listen for a specific command...

```
def on_command(cmd):
    print("CMD:", cmd)
```

# Recipes

## Place a block above a player's head

```python
player = p.player('jeremylightsmith')
p.place_block('glass', player.x, player.y + 2, player.z)
```
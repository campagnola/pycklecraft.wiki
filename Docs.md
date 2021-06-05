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

To place a block of type 'GLASS' at x,y,z of 200, 300, -500:

```python
p.place_block('GLASS', 200, 300, -500)
```

the 'type' will be one of [[Block Types]]

## Get all players

```python
players = p.players

=> [{"rotation"=>[-4.4999704, -351.89972], "name"=>"jeremylightsmith", "id"=>1121, "position"=>[100.50084227348208, 68.0, -128.58622119695713]}]
```

## Get specific player

```python
player = p.player('jeremylightsmith')
player.data
=> {"rotation"=>[-4.4999704, -351.89972], "name"=>"jeremylightsmith", "id"=>1121, "position"=>[100.50084227348208, 68.0, -128.58622119695713]}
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

## Lift boot

If you are playing with the "boot" enabled, you won't be able to kill mobs, break blocks, or pickup items. You can lift this "boot" for 30 seconds by calling:

```
p.lift_boot()
```

# Recipes

## Place a block above a player's head

```python
player = p.player('jeremylightsmith')
p.place_block('GLASS', player.x, player.y + 2, player.z)
```
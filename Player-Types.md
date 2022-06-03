WOOPY WIP!
# Introduction

There are different types of Players to be configured in Cotton.

# Grid

In Grid; you are viewing the player from above, but locked to a grid. It can move freely in all directions but only to locations on the grid. This is also the player style which probably reminds you the most of how things would work in Pulp.

## Settings

```lua
tileSize = 16
transitionMovement = true
transitionSpeed = 2
allowDiagonalMovement = false
```

## Topdown

Topdown: means you are viewing the player from above, but not locked to a grid. It can move freely in all directions.

## Settings

```lua
player_speed = 5
player_acc = 1
player_ground_friction = 0.8
player_air_friction = 0.3
jump_grace = 0.1
jump_buffer = 0.1
jump_long_press = 0.12
jump_velocity = -15
gravity_up = 80
gravity_down = 130
player_max_gravity = 40
```

# Platformer

With Platformer you are viewing the player from the side. This player type has gravity, AND is not locked to a grid. It can move freely in all directions except up and down. Moving up and down is possible by button and is affected by gravity.

## Settings

```lua
player_speed = 4
player_acc = 1
player_ground_friction = 0.8
```
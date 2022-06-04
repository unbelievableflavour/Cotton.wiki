# Introduction

There are different types of Players to be configured in Cotton. You can change the player type by changing the `config.playerType` variable in the `config.lua`. (More info can be found here: [Config Variables](https://github.com/unbelievableflavour/Cotton/wiki/Config-Variables))

# Grid

In Grid mode, you are viewing the player from above, but locked to a grid. It can move freely in all directions but only to locations on the grid. This is also the player style which probably reminds you the most of how things would work in Pulp.

<p align="center">
    <img src="https://raw.githubusercontent.com/unbelievableflavour/cotton/master/Docs/images/showcase/player_grid.gif" />
</p>

## Settings

```lua
tileSize = 16

transitionSpeed = 2
allowDiagonalMovement = false
```
### transitionMovement

```lua
self:setProperty("transitionMovement", 3)
```

### transitionSpeed

```lua
self:setProperty("transitionSpeed", 2)
```

-- tileSize has to be in table of transitionSpeed. Examples: 
* 2=OK
* 3=NOT OK
* 4=OK
* 6=NOT OK
* 8=OK

## Topdown

In topdown mode, you are viewing the player from above, but not locked to a grid. It can move freely in all directions.

<p align="center">
    <img src="https://raw.githubusercontent.com/unbelievableflavour/cotton/master/Docs/images/showcase/player_topdown.gif" />
</p>

## Settings

```lua
playerSpeed = 4
playerAcceleration = 1
playerGroundFriction = 0.8
```

# Platformer

With Platformer, you are viewing the player from the side. This player type has gravity, AND is not locked to a grid. It can move freely in all directions except up and down. Moving up and down is possible by button and is affected by gravity.

<p align="center">
    <img src="https://raw.githubusercontent.com/unbelievableflavour/cotton/master/Docs/images/showcase/player_platformer.gif" />
</p>

## Settings

```lua
playerSpeed = 5,
playerAcceleration = 1,
playerGroundFriction = 0.8,
playerAirFriction = 0.3,
jumpGrace = 0.1,
jumpBuffer = 0.1,
jumpLongPress = 0.12,
jumpVelocity = -15,
gravityUp = 80,
gravityDown = 130,
playerMaxGravity = 40
```
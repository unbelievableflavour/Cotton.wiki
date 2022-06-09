# Introduction

Cotton contains some handy referencing variables.

# variables

## game

```lua
cotton.game
```

Contains a reference to the current game. 
You can use this to call events and functions on the current game like so:
```lua
cotton.game:load()
```

## room

```lua
cotton.room
```

Contains a reference to the currently active room.
You can use this to call events and functions on the current room like so:
```lua
cotton.room:enter()
```

## player

```lua
cotton.player
```

Contains a reference to the currently active player.
You can use this to call events and functions on the current player like so:
```lua
cotton.player:enter()
```
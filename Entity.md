An entity in Cotton is an interactable sprite that you can write custom code for.

# Setting collision type
Cotton supports all Playdate SDK collision types. By default an entity will collide with the player by `freeze`.

Collision type can be set like so:
```lua
self:setCollisionType(collisionTypes.overlap)
```

Possible options:
```lua
collisionTypes.freeze
collisionTypes.slide
collisionTypes.overlap
collisionTypes.bounce
```

# Setting an image

The image can be set like so:
```lua
self:setImage("images/floppy")
```

# Setting an animated image

An animated image can be set like so:
```lua
self:setImage("images/floppy", { animated = true, delay = 500, loop = true })
```

# Removing an entity

An entity can be removed like so:
```lua
self:remove()
```
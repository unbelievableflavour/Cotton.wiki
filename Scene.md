Cotton comes with an integrated `scene` switching library. This makes it possible to completely switch out of your current level/game, do something else like show a cutscene, and then come back!
The default scene is loaded in `main.lua` with the `scene.set` function.

# Functions

## Push

You can add additional scenes by calling:
```lua 
scene.push(yourScene)
```
## Back

You can go back to the previous scene like so:
```lua
scene.back()
```

## Scene functions 
```lua
local secondScene = {
}

function secondScene.init()
    log("back!")
    scene.back()
end
```
Panels is an awesome library that can add comic-like cutscenes to your Cotton projects.

![panels_with_cotton](https://user-images.githubusercontent.com/3491721/188434364-997023bc-7ba1-4e72-8ede-5a9d59cd23de.gif)

1. Download Panels from: https://github.com/cadin/panels/tree/cutscene-support
1. Add Panels to your Cotton project under `Source/libraries/panels`.
1. Add `import "libraries/panels/Panels"` to the top of your `main.lua` file.
1. Wherever you want to add a cutscene, just add the following code:
```
local comicData = {
    { -- Sequence 1
        title = "Chapter 1",
        panels = { -- a list of PANELS for Sequence 1
            { -- Panel 1
                layers = {
                    -- list of layers for panel 1
                }
            },
            { -- Panel 2
                layers = {
                    -- list of layers for panel 2
                }
            }
        }
    },
}

function afterCutScene()
    scene.back()
end

scene.startCutScene(comicData, afterCutScene)
```
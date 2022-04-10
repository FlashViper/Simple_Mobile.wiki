## Creating the Scene

Go to the levels subfolder within the project. You should see a file called `Level_Template.tscn`

Right click on this level, and select `New Inherited Scene`. Godot should now open up a new tab with this new scene in it.
You can think of this scene (kinda) like a fork on Github. Any changes made to the original scene (in this case,`Level_Template.tscn`) will be propagated to this new scene. Any changes made to the new scene, however, will remain local to it.

Now would be a good time to save the scene. Press [Ctrl/Command]+S. You will be prompted to choose a scene name and a file location within the project. For ease of access, put it inside the levels folder.

## Parts of the Level

- Background:
- Tilemap:
- Player:
- LevelBounds
- Checkpoint: 
- GUI: 

### Adding Mechanics

[in the `Mechanics` subfolder, should be *.tscn]

### Editing Children

[Right click, select `editable children`]

## Decorating

[not much decoration for now, but can use background layer]

## Adding the level to the game

[open Levels/LevelOrder.txt]
[add header with folder name]
[add level name]
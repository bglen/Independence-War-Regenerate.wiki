Need something to work on? Look at the [Issues Section.](https://github.com/bglen/Independence-War-Regenerate/issues)

## What You Should Know

- I-War Regenerate is being developed in the Unity3D game engine
- As such, the entire game is made using scripts attached to gameObjects and prefabs
- Missions are created using scene files
- The main menu is also a scene file
**- All development, bug testing, script making should be done in the Instant Action scene**
- Missions may have more than one scene file, one for each change in star system
 - this means that if you had a mission were you went Earth L4 > Midway L4 > Earth L4 you would have 3 scene files, having Unity load the next one as you jumped
 - you would use the Earth and Midway star system template scenes to create the mission
 - for infinity battle/instant action, where free interstellar travel between star systems has been unlocked, there would be a separate set of scenes created(essentially the star system templates)
- all ships/stations/entites should be stored as prefabs(see how Unity games are made)

### Creation of Art(textures/models/audio)

- Unity prefers .blend(Blender) and .fbx model files
- when making models, make sure they are to scale(although they can be re-sized in Unity)
- when modeling put in a good amount of detail(detail can always be removed)
- a good way to keep everything in the model to scale is to build on the original models(or use them as a reference layer)
- all moving/detachable/interchangeable parts should be separate models(corvette pbc is a separate model from the main ship, same with the command module)
[Mod Download](https://www.nexusmods.com/hogwartslegacy/mods/1192)

# How to implement in your mod

## Adding to your project
In the `Content/CustomContent` directory run `git clone https://github.com/Tangerie/Spellbound.git` and then open the uProject

## Registering
On your `EventBeginPlay` add the following node. Note: It's best to bind in an actor rather than the map level.

![image](https://user-images.githubusercontent.com/42930268/228121987-83e60adb-4021-48d6-a311-9a9d12d052fa.png)

**Parameters** \
*Action* - The struct containing the default keys, mod name and event name \
*On Pressed* - The event to be called on key press

You can break the Action pin to make things easier (as seen in the image above) to give the following parameters

*Default Keys* - The default keybinds to be used (multiple keybinds can be assigned but currently only the first will be used) \
*Mod Name* - The name of your mod (to be shown in the config menu) \
*Event Name* - The name of your keybind (to be shown in the config menu)


## Elder Wand Example (from ExampleBPAppaMod)
**Before**
![image](https://user-images.githubusercontent.com/42930268/228138859-a8973979-1b66-43dd-ad94-0170dad803bc.png)

**After (Using Spellbound)**
![image](https://user-images.githubusercontent.com/42930268/228140854-ac783e4b-310c-4eea-b2d8-9a52d358c829.png)



[Mod Download](https://www.nexusmods.com/hogwartslegacy/mods/1192)

# How to implement in your mod

## Adding to your project
In the `Content/CustomContent` directory run `git clone https://github.com/Tangerie/Spellbound.git` and then open the uProject

## Registering
On your `EventBeginPlay` add the following node

![image](https://user-images.githubusercontent.com/42930268/228121987-83e60adb-4021-48d6-a311-9a9d12d052fa.png)

**Parameters** \
*Action* - The struct containing the default keys, mod name and event name \
*On Pressed* - The event to be called on key press \

You can break the Action pin to make things easier (as seen in the image above) to give the following parameters

*Default Keys* - The default keybinds to be used (multiple keybinds can be assigned but currently only the first will be used) \
*Mod Name* - The name of your mod (to be shown in the config menu) \
*Event Name* - The name of your keybind (to be shown in the config menu) \


## Full Example
![image](https://user-images.githubusercontent.com/42930268/228122654-132a9b26-1651-4f4a-8853-f76935af57fe.png)

This creates a keybind with the `Tab` key. (Note: If you don't have the same parameters on a node, try breaking the struct pin or using a `Make struct` pin)


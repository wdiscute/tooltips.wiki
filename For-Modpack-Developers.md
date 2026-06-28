> [!TIP] 
> All of LibTooltips' tooltips are driven through Translation Keys. 
> 
> This means that if you wish to modify or add new tooltips all you need is to edit the language file (`assets/minecraft/lang/en_us.json` for english) and add your translations! LibTooltips will handle everything else.

# Adding a Tooltip to an Item
To add a tooltip simply add a translation key inside your translation file following this syntax:

`"tooltip.minecraft.diamond.0" : "This is an example of a Tooltip!"`

![image](https://github.com/user-attachments/assets/2f546536-ea63-4e6c-9335-156ed951ed13)

![image](https://github.com/user-attachments/assets/78c933a9-3bd7-4aa7-a095-87e30f85a773)

Every tooltip must start with `tooltip.namespace.path.0`. If you wish to add another line, you do `tooltip.namespace.path.1` etc.

# Adding a Permanent Tooltip to an Item

Similar to expandable tooltips, add a translation key like so

```
"tooltip.always.minecraft.gold_ingot.0" : "This tooltip will always show, even without shift being pressed!"
```

![image](https://github.com/user-attachments/assets/0af86d47-7d07-4931-9b96-2354c6e6a07b)

# Text Processors

LibTooltips comes bundled with a few Text Processors. [New processors may be added by mods through java code.](https://github.com/wdiscute/tooltips/wiki/For-Mod-Developers).

Text processors can be used in the form of `<tags>`. See the examples below for usages and built-in text processors.

## `<ltrgb>`

This processor will color the text inside the tag into per-letter cycling RGB

`"tooltip.minecraft.diamond.0" : "This is <ltrgb>rgb text!</ltrgb> wow"`

![image](https://github.com/user-attachments/assets/1171060d-72e9-44bd-b898-60909ea1c265)


## `<ltcolor>`

This processor will color the text inside based on parameters given to it.

### The available parameters are:

`color=FF33AA` or `c=FF33AA` - Add a color to the cycle

`phase=1` or `p=1` - Set the phase speed (how far ahead in color each letter is)

`wave=10` or `w=10` - Set the duration of the wave (how long each cycle lasts)

`uniform` - The entire text will be colored uniformly

`"tooltip.minecraft.diamond.0" : "Such a <ltcolor>c=ffCC66;configurable color syntax!</ltcolor> wow"`

![image](https://github.com/user-attachments/assets/743478b9-f7a7-4918-94d4-bde6b3ce1fd2)

`"tooltip.minecraft.diamond.0" : "Such a <ltcolor>c=ffCC66;c=22AAFF;c=3377AA;p=6;w=5;configurable color syntax!</ltcolor> wow"`

![image](https://github.com/user-attachments/assets/5315b640-6e77-4f16-a39e-d6a8f9e94e93)

## `<ltkeybind>`

This processor takes in a keybind key and replaces it with it's human-readable name. This is used for the expand keybind so it dynamically displays the correct keybind set by the user.

`"tooltip.minecraft.diamond.0" : "Your sprint key is <ltkeybind>keybind=key.sprint;§7</ltkeybind>"`

![image](https://github.com/user-attachments/assets/8eaca748-c694-4ce1-9bb1-1c427f72bad8)

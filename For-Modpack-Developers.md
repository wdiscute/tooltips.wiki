> [!TIP] 
> All of LibTooltips' tooltips are driven through Translation Keys. 
> 
> This means that if you wish to modify or add new tooltips all you need is to edit the language file (`assets/minecraft/lang/en_us.json` for english) and add your translations! LibTooltips will handle everything else.

# How to use
In your translation file do something like:

```
  "tooltip.minecraft.diamond.0" : "wow a fancy <ltrgb>RGB rainbow!</ltrgb>",
  "tooltip.minecraft.diamond.1" : "You can add more lines by just simply doing .1 .2 etc!",
```

![image](https://github.com/user-attachments/assets/f3df97fd-1ec3-421b-b3ea-98b58d27433c)


## Adding a Tooltip to an Item
To add a tooltip all you need to do is add a key inside your translation file following this syntax:

`"tooltip.minecraft.diamond.0" : "This is an example of a Tooltip!"`

![image](https://github.com/user-attachments/assets/2f546536-ea63-4e6c-9335-156ed951ed13)

![image](https://github.com/user-attachments/assets/78c933a9-3bd7-4aa7-a095-87e30f85a773)

Every tooltip must start with `tooltip.namespace.path.0`. If you wish to add another line, you do `tooltip.namespace.path.1` etc.

## Adding a permanent tooltip

Similar to "shift" tooltips, add a translation key like so

```
"tooltip.always.minecraft.gold_ingot.0" : "This tooltip will always show, even without shift being pressed!"
```

![image](https://github.com/user-attachments/assets/0af86d47-7d07-4931-9b96-2354c6e6a07b)

##Available tags

Currently LibTooltips only comes bundled with the `<ltrgb>` tag! To add a new tag and text processor check the Mod Developer's wiki page.

## Editing the [Shift] text

LibTooltips will automatically add the `[Shift]` text. If you wish to change this text you need to overrite the following translation keys to whatever you wish to use instead.
```
  "tooltip.libtooltips.generic.shift_up": "§7⏬ [Shift] ⏬",
  "tooltip.libtooltips.generic.shift_down": "§7⏫ [Shift] ⏫",
```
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

<img width="298" height="211" alt="image" src="https://github.com/user-attachments/assets/097d14b5-476a-4204-91bb-1abe5a3cf452"/>

<img width="569" height="213" alt="image" src="https://github.com/user-attachments/assets/ec9c6a5e-b835-4cc2-82bc-a473c46f1e62" />

Every tooltip must start with `tooltip.namespace.path.0`. If you wish to add another line, you do `tooltip.namespace.path.1` etc.

## Adding a permanent tooltip

Similar to "shift" tooltips, add a translation key like so

```
"tooltip.always.minecraft.gold_ingot.0" : "This tooltip will always show, even without shift being pressed!"
```
<img width="709" height="69" alt="image" src="https://github.com/user-attachments/assets/e0bf9c7d-244f-4980-b60a-571a78d241c1" />


## Adding colors!
If you wish to add colors to your tooltips or item names, consult [Ember's Text API documentation](https://tysontheember.dev/embers-text-api/intro/)!

LibTooltips will automatically parse the markdown directly from

## Editing the [Shift] text

LibTooltips will automatically add the `[Shift]` text. If you wish to change this text you need to overrite the following translation keys to whatever you wish to use instead.
```
  "tooltip.libtooltips.generic.shift_up": "⏬ §l§3[Shift]§r ⏬",
  "tooltip.libtooltips.generic.shift_down": "⏫ §l§6[Shift]§r ⏫",
```
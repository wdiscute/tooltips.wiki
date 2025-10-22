### All of LibTooltips' tooltips are driven through Translation Keys. 

This means that if you wish to modify or add new translation keys all you need is to edit an existing `en_us.json` (or whatever other language you want!) or make your own inside a resourcepack with whatever tooltips you want!

## Adding a Tooltip to an Item
To add a tooltip all you need to do is add a key inside your translation file following this syntax:

`"tooltip.minecraft.diamond.0" : "This is an example of a Tooltip!"`

<img width="298" height="211" alt="image" src="https://github.com/user-attachments/assets/097d14b5-476a-4204-91bb-1abe5a3cf452"/>

<img width="569" height="213" alt="image" src="https://github.com/user-attachments/assets/ec9c6a5e-b835-4cc2-82bc-a473c46f1e62" />

Every tooltip must start with `tooltip.namespace.path.0`. If you wish to add another line, you do `tooltip.namespace.path.1` etc.

## Adding a custom name to an Item
You may also change the name of the item using `tooltip.namespace.path.name` like so:

`"tooltip.minecraft.diamond.name" : "Super Shiny Diamond!"`

<img width="471" height="108" alt="image" src="https://github.com/user-attachments/assets/b583a040-1db4-4362-801e-5e0a7f1e4f53" />

This will only change the name when hovering the inventory, other UIs might not respect it and will instead default to the normal name.


## Adding colors!
If you wish to add colors to your tooltips or item names, all you need to do is use the `<rgb>` and `<gradient>` tags!

`"tooltip.minecraft.diamond.0" : "This text <rgb>will be RGB</rgb> now!"`







### Editing the [Shift] text

LibTooltips will automatically add the `[Shift]` text. If you wish to change this text
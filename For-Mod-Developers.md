# Adding LibTooltips to your project

I highly recommend you use the jar-in-jar system, which will embed the library within your mod's jar file, meaning players won't have to download it separately.

To do so, first add Modrinths' Maven repository into your `build.gradle`'s repositories section like so:

```
repositories {
    //modrinth
    maven {
        url = "https://api.modrinth.com/maven"
    }
}
```

After adding the repository, you can then add LibTooltip as a jar-in-jar dependency, like so:
```
dependencies {
    //libtooltips
    jarJar(implementation("maven.modrinth:libtooltips:2.2-NEOFORGE-1.21.1"))
}
```

Now reload gradle and you should have access to LibTooltip!
Note: When using forge's gradle plugin you might need to `fg.deObf()`

# Adding a new processor

To add a new processor simply call `Tooltips#registerProcessor` passing in your TriFunction which returns a MutableComponent based on the input text.

It is recommended to add a prefix to your tag to prevent incompatibilities with other mods that use tag based text parsing.

As an example let's register a new processor that simply displays the itemstack name

First we create the handler, this could also be done in a lambda.
```
public static MutableComponent process(String text, ItemStack stack, Entity entity)
{
    if(stack == null) return Component.literal(text);
    return Component.literal(text).append(stack.getDisplayName());
}
```

Then we register the processor by calling `Tooltips#registerProcessor` anywhere. Ideally in your mod's contructor.

```
registerProcessor("stack", MyClass::process);
```

We can now add a tooltip to our translation file like so
```
"tooltip.minecraft.diamond.0" : "This is a stack of <stack></stack>"
```

![image](https://github.com/user-attachments/assets/f594ba75-f563-47b2-8b84-b7301cf6cac3)

# Using LibTooltips In code

The main way you'll be using LibTooltips in your code is if you want to make use of it's text processor for rendering text in a GUI.

For example, to display `this is <ltrgb>RGB text!</ltrgb>` in my GUI, you should use `Tooltips#resolveTagsToComponent` which returns a `MutableComponent` which you can then render.

Ready to add your tooltips through translation keys now? Head over to the [Modpack Developers area!](https://github.com/wdiscute/tooltips/wiki/For-Modpack-Developers)
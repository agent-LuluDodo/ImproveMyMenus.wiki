If you want to customize ImproveMyMenus using a [resource pack](https://minecraft.wiki/w/Resource_pack), this page is for you.

All files specific to ImproveMyMenus should use the `improvemymenus` namespace instead of the usual `minecraft`.

# Language

All translations used by ImproveMyMenus can be found [here](https://github.com/agent-LuluDodo/ImproveMyMenus/tree/master/src/main/resources/assets/improvemymenus/lang).

If you are planning on adding new translations for debug options added by other mods, do the following:

First, you need to find the ID of the debug option, it should be in the following format: `{namespace}:{path}`.
You can find the ID of any option by hovering over it.

![](https://github.com/user-attachments/assets/c472ece3-a406-4774-a875-8b3163f008a3)

Second, you need to create the new translation. If you haven't already now is the time to create a new language file.
The key for the new translation is derived from its ID using the following formula: `improvemymenus.{namespace}.debug.options.{path}`.
It would be `improvemymenus.fabric.debug.options.active_renderer` in the example.

If your ID is missing the namespace, you should also omit it in the translations ID. 
(e.g. `improvemymenus.debug.options.biome`)

The contents of your file should look something like this:

```json
{
  "other": "translations",
  "improvemymenus.fabric.debug.options.active_renderer": "Active Renderer"
}
```

Optionaly, you can also add a tooltip, this can be achieved by appending `.tooltip` to the id. (`improvemymenus.fabric.debug.options.active_renderer.tooltip` in the example)

For more information on language files and their structure visit the [Minecraft Wiki](https://minecraft.wiki/w/Resource_pack#Language).

# Textures

You can also customize the textures used by ImrpoveMyMenus, the relevant files can be found [here](https://github.com/agent-LuluDodo/ImproveMyMenus/tree/master/src/main/resources/assets/improvemymenus/textures/gui/sprites).

To change a texture simply include the new texture at the same location in your resource pack.
Note that textures for my mod use the namespace `improvemymenus`, storing them together with Minecrafts textures under `assets/minecraft` won't work, they need to be stored under `assets/improvemymenus`!

For information on the .mcmeta files visit the [Minecraft Wiki](https://minecraft.wiki/w/Resource_pack#GUI).

# Text Adjustments

While redesigning the "Debug Options" screen I had to slightly move the button text, instead of hard-coding the change I made this change data driven.

The relevant files can be found [here](https://github.com/agent-LuluDodo/ImproveMyMenus/tree/master/src/main/resources/assets/improvemymenus/text_adjustments).

Upon opening `debug_option.json` you should see this:

```json
{
  "left": 1,
  "center": 0,
  "right": -1
}
```

The value corresponds to the number of pixels to move the text to right.
`left` refers to the `OFF` text, `center` to the `In Overlay` text and `right` to the `Always` text.

In the example the `OFF` text is moved 1 pixel to the right, the `In Overlay` text stays where it was and `Always` is moved 1 pixel to the left.
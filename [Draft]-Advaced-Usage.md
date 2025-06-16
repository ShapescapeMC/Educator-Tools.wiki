This guide explains how to use advanced features from Educator Tools.


## Custom Letter Blocks

Educator Tools allows you to generate your own letter blocks, with your favorite font, color and background. Make sure to read the [Contribute Page](/ShapescapeMC/Educator-Tools/wiki/Contributing) first.

Once your development environment is set up, you'll need to go to the custom block system template located in `regolith\filters_data\system_template\letter_blocks` and open the `_scope.json` file.

This Json file contains an array of objects called `letter_sets`. To add a new set of letters you can add a new object to the array:

```json
{
	"id": "my_custom_rainbow_set", // ID of the set, used only for debugging
	"font_size": 48, // Size of the character in the texture
	"text_color": [10, 10, 10, 255], // Color of the character in the hex RGBA format (A is transparency)
	"image_size": [64, 64], // Texture size, both number should be the same
	"font_path": "fonts/AzeretMono-Black.ttf", // Font used. Fonts should be located in the fonts/ folder
	"background_image_path": "letter_blocks/rainbow.block.png", // Path of the background image
	"suffix": "rainbow", // This suffix will be added to the item name. This cannot be null
	"antialias": true, // Whether or not to use the antialias feature
	"letters": [
		{
			"char": "A", // The char that will be used. This can either be a char or an escape char.
			"safe_name": "A", // Safe name of the char, mostly used for symbols that cannot be used on Windows
			"group": "letter" // Which group should we add this to. It can be anything.
		},
		{
			"char": "B",
			"safe_name": "B",
			"group": "symbol"
		}
	]
}
```

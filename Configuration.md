⚙️ **Compressor Definition**

Each compressor is defined inside a .yml file inside the plugin’s /compressors folder.
Example: CoinCompressor.yml

🔑 **Block Types and Permission**

* The block section defines how the compressor is recognized in-game.

* `MATERIAL` → A vanilla Minecraft block
* Example: ANVIL, BEDROCK, FURNACE

* `SERVER_ITEM` → A custom item saved using ItemEdit’s ServerItem system
* Example: coin_compressor

* There is a permission for each compressor. You can edit it through gui or config.

💾 **Using SERVER_ITEM**

To use a custom item as a compressor or recipe ingredient, first save it with ItemEdit:

* `/serveritem save <name>`

Example:

* /serveritem save coin_compressor - this is the name would be use in the GUI Editor or Config.

🍳 Recipes

Each recipe has 3 main parts: input, output, and delay.

Fields:

* `type: MATERIAL (vanilla item) or SERVER_ITEM (custom ItemEdit item)`

* `id: The item/block ID (example: STONE, GOLD_INGOT, coin_item)`

* `amount: How many items required/produced`

* `delay: Processing time in ticks (20 ticks = 1 second)`

You don't have to worry, things in /compressor edit <compressor> will tell you what to do.

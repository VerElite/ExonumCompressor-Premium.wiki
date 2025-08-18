⚙️ **Compressor Definition**

Before you u run /compressor make sure server-item of yours is exist so it much easier to put in the config/gui editing. Read down below how to add a new one.

Each compressor is defined inside a .yml file inside the plugin’s /compressors folder.
Example: CoinCompressor.yml

```
# ==========================
# Coin Compressor Definition
# ==========================
# This file defines a block compressor.
# A "compressor" takes certain items (input) and converts them into other items (output)
# according to the recipes you set here.

# do not change this name
name: #example   # Display name of this compressor (used internally for info/logs, not for commands) (name will be recognized in the folder name. #example.yml)

# [Important] Using A Vanilla MATERIAL will block it from placing it. Recommended using SERVER_ITEM
block:
  type: MATERIAL         # The source type of the compressor block item
    # - MATERIAL = vanilla Minecraft item/block
    # - SERVER_ITEM = custom ItemEdit item
    # If you create a "coin_compressor" custom item in ItemEdit later,
  # change this to: type: SERVER_ITEM
  id: ANVIL              # The vanilla Minecraft block to represent the compressor.
  # If you later use SERVER_ITEM, change to: id: coin_compressor
  # Setup your own permission, preventing compressor from activate.
  permission: 'exonumcompressor.example'

recipes:
  # === Recipe 1 ===
  gold_to_block:
    input:
      type: SERVER_ITEM  # Input type for this recipe. SERVER_ITEM is a custom item type from ItemEdit
      id: gold_coin      # Must match the ItemEdit ID for your gold coin
      amount: 9          # Number of input items required
    output:
      type: MATERIAL     # Output type is a vanilla block
      id: GOLD_BLOCK     # Vanilla Minecraft block name
      amount: 1          # Number of output items produced
    ticks: 20            # Processing delay (20 ticks = 1 second)

  # === Recipe 2 ===
  block_to_coin:
    input:
      type: MATERIAL     # Input type for this recipe
      id: STONE          # Vanilla Minecraft material name
      amount: 4          # Number of input items required
    output:
      type: SERVER_ITEM  # Output type is a custom ItemEdit item
      id: gold_coin      # Item ID for gold coin in ItemEdit
      amount: 1          # Number of output items produced
    ticks: 40            # Processing delay (40 ticks = 2 second)
```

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

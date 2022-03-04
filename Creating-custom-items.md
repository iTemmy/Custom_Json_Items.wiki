Each of the custom items are created as .json files in the folder item in the plugin's data folder (`plugins/Custom_Json_Items_1/item`).

Here is an example of a custom item using the held item attribute 
```JSON
{
  "ITEM": {
    "name": "&2&oExample item 1",
    "material": "DIAMOND_SWORD",
    "model": 1,
    "damage": 5
    "damageslot": "HAND"
    "health": 5,
    "healthslot": "HAND"
    "attackspeed": 6
    "attackspeedslot": "HAND"
    "enchants": ["SHARPNESS;4,LOOTING;2,MENDING;1"],
    "unbreakable": true,
    "lore": ["&5The is the first line of lore","&b&lThis is the second line of lore","&e&kThis is the third line of lore"],
    "attributes": {
      "HELDITEM": {
        "hand": "main",
        "INCREASE_DAMAGE": "3"
      }
    },
    "requires": "exampleItem2,exampleItem3"
    "ingredients": {
      "A": "EXAMPLEITEM2",
      "N": "EXAMPLEITEM3",
      "S": "STICK"
    },
    "recipe": [
      " A ",
      "ANA",
      " S "
    ]
  }
}
```
# Name
The naming of the item is required and can be anything and it supports colour codes such as & 1-0 a-f as well as formatting codes like & k-o.
# Material
The material is just the item type that is required and can be found [here](https://purpurmc.org/javadoc/org/bukkit/Material.html).
# Model
The model is the custom model data for the item which is not needed but allows you to give the custom items custom textures as long as they have been assigned in your texture pack. The model number can be any number up to 2,147,483,647.
# Damage 
This uses the vanilla attribute minecraft:generic.attack_damage to increase the attack damage of the player or entity holding the item in the slot written in the damageslot section, the useable slots can be found [here](https://purpurmc.org/javadoc/org/bukkit/inventory/EquipmentSlot.html).
# health
This uses the vanilla attribute minecraft:generic.max_health to increase the health of the player or entity holding the item in the slot written in the healthslot section, the useable slots can be found [here](https://purpurmc.org/javadoc/org/bukkit/inventory/EquipmentSlot.html).
# Attackspeed
This uses the vanilla attribute minecraft:generic.attack_speed to reduce the time needed between attacks for the player or entity holding the item in the slot written in the attackspeedslot section, the useable slots can be found [here](https://purpurmc.org/javadoc/org/bukkit/inventory/EquipmentSlot.html).
# Enchants
The enchants are not required and if you don't want your item to have any enchants you can just remove this section but if you want to add enchants the enchants name are just the regular vanilla ones and if there is a space in the name the space just needs to be replaced with an underscore(`_`).
# Lore
The lore is not needed and if you don't want your custom item to have any lore you can just remove this section, but like the name the lore has support for all the colour codes & 1-0 a-f and support for formatting codes & k-0 and the amount of lore you can add is not limited by the plugin but by what you can have in Minecraft. Each line of lore is surrounded by quotation marks(`"`) and you can have different formatting for each line if you want and multiple formats happening in a single line as well.
# unbreakable
The unbreakable section is just a boolean value (true or false) and it just applies the item flag to make the item unbreakable
# Attributes
These attributes are the custom attributes that have been created using this plugin and they will be formatted a little differently depending on which attribute you want to use on the item, for more detail on each of the attributes please go to that section of the wiki. _Still thinking about how to properly write this section out._
# Required
This section is where you put any custom items that are required for crafting this custom item, if you don't require custom items to craft this item then you don't need this section. The formatting for this section is just the name of the item and separating the items by a comma(`,`).
# Ingredients
The ingredients section is where you list the items that are needed to craft this custom item and you can put custom items in this section as well, the letter to the left of the item is the letter used to mark the item's location in the crafting grid, the items on the right should be written in all capitals to ensure they are read correctly by the plugin.
# Recipe
The recipe section shows the layout of the items when they are placed into the crafting grid to craft this custom item, you **MUST** use the characters that you assigned to the items in the previous section, the recipe section where it shows the crafting grid is **ALWAYS** 3 across and 3 down.
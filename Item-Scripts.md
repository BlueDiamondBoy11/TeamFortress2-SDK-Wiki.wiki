# tf_weapon_*.txt/ctx Script files
**Location:** _assets/scripts_

These files contain the data for a weapon types common functionalities such as reload time, shot delay, damage, bullet spread, ammo, sounds, model/animation locations.
(Depending on the game, in live the model/animations have been moved to the following section's file items_game

Complete list of features here eventually.. hopefully

# items_game
**Location:** _assets/scripts/items_

This file contains a master list of definitions for all the options that can be applied to items, and the items themselves with their options (ex: quality, localization names, which class can use it, stat changes)

The methodology is that there are base weapon types such as tf_weapon_fists that are used as a base prefab so the game will run the fist code for those weapons

## "qualities"
Different identifiers to give items certain backpack/loadout effects like changed border colours, stuff like strange, vintage, or haunted.

## "colors"
No clue yet, to be written

## "equip_regions_list"
A list of body locations used to specify what a cosmetic item changes on the body

## "equip_conflicts"
A list of equip regions that block items that share the same space

## "prefabs"
The definitions of items weapons bases, items/other prefabs inherit the settings of the prefab they are based on making it easier to make a new weapon or item with different options that function, code-wise, identically but can have different stats, names, and item pictures/qualities.

## "items"
The final definitions of each item with their options, most options are already set from the prefab that item is based off of but can have them set or overridden specifically in this final definition if need be.

## item / prefab options
* name: unlocalized name
* prefab: the prefab to use the options of
* item_name: localized name
* item_quality: the quality the item should have
* item_logname: name for console logging
* item_iconname: I don't know, sorry, probably the name for pictures or something?
* attributes:

        "attributes"
        {
            "<attribute name, can be whatever>"`
            {
                "attribute_class" "<the attribute_class of the attribute to apply>"
                "value" "<the number value to apply with this attribute>"
             }
        }


## "attributes"
Definitions for all stat changes that items can have applied to them 
* name: The name of the attribute
* attribute_class: the in-code class name for the attribute and the name used when applying attributes to items
* description_string: localized attribute description 
* description_format: how the attribute affects the numbers, percentage or additive. _value_is_additive : value_is_percentage_
* hidden: if they attribute should be shown on the item. _0 : 1_
* effect_type: if the attribute increases or decreases the stat. _positive : negative_
* stored_as_integer: if the attribute value is stored as an integer or (float)? _0 : 1_
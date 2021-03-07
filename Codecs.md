# General:
All codecs follow the format of:
<br/>{
<br/>  "codec": "<codec name>",
<br/>  (info for codec following this)
<br/>}

## Table of Contents:
[Armor Materials]()
<br/>[Tool Materials]()
<br/>[Item Groups]()
<br/>[Status Effects]()
<br/>[Potions]()
<br/>[Fluids]()
<br/>[Blocks]()
<br/>[Items]()
<br/>[Render Layers]()
<br/>[Painting Motives]()

## Armor Materials:
1) Default Codec ("datadriver:default)
  * "durability" (Integer Array) - the durability of a material, head -> foot
  * "protection" (Integer Array) - the protection an armor piece provides, head -> foot
  * "enchantability" (Integer) - how easily / how good an enchantment a table will provide.
  * "equip_sound" (Identifier) - sound played when armor is equiped.
  * "repair_ingredient" (Identifier Array) - which items (by Identifier) can be used to repair the armor type.
  * "name" (String) - used for which file is selected for the texture (under textures/models/armor/< name>.png)
  * "toughness" (Float, optional) - From the Fabric wiki: "This is a second protection value where the armor is more durable against high value attacks. Value goes as 'X.0F'". Defaults to 0.0F
  * "knockback_resistance" (Float, optional) - How much to resist knockback. Defaults to 0.0F.

## Tool Materials:
1) Default Codec ("datadriver:default")
  * "durability" (Integer) - the universal durability for any given tool of this tool material.
  * "mining_speed" (Float) - the speed at which blocks are mined by this tool material.
  * "attack_damage" (Float) - attack damage of tools of this type.
  * "mining_level" (Integer) - the max tier of blocks that can be harvested by this. See the Minecraft Gamepedia entry about [Tiers](https://minecraft.gamepedia.com/Tiers).
  * "enchantability" (Integer) - how easily / how good an enchantment a table will provide.
  * "repair_ingredient" (Identifier Array) - which items (by Identifier) can be used to repair the armor type.

## Item Groups:
1) Default Codec ("datadriver:default")
  * "identifier" (Identifier) - the name of the group, used for registry grabs by items and for the translation.
  * "display_stack" (Identifier) - the identifier of the stack used for display purposes.

## Status Effects:
### Prerequisites:
1) The EffectUpdate codec:
  * "type" (Enumeration of "heal", "damage", "exhaustion", or "hunger") - what type of effect this has.
  * "float_amount" (Float, optional) - used by "heal", "damage", and "exhaustion" for amount, used by "hunger" for saturation amount.
  * "int_amount" (Integer, optional) - used by "hunger" for food bar amount
  * "damage_source" (String, optional) - source of damage. Can be: "inFire", "lightningBolt", "onFire", "lava", "hotFloor", "inWall", "cramming", "drown", "starve", "cactus", "fall", "flyIntoWall", "outOfWorld", "generic", "magic", "wither", "anvil", "fallingBlock", "dragonBreath", "dryout", or "sweetBerryBush".
  * "can_be_amplified" (Boolean) - whether an effect can have a stronger effect if leveled up.
2) The AttributeModifier codec:
  * "attribute" (Enumeration of "generic.max_health", "generic.follow_range", "generic.knockback_resistance", "generic.movement_speed", "generic.flying_speed", "generic.attack_damage", "generic.attack_knockback", "generic.attack_speed", "generic.armor", "generic.armor_toughness", "generic.luck", "zombie.spawn_reinforcements", or "horse.jump_strength")
  * "amount" (Double) - how much to modify the attribute. Can be negative or positive.
  * "operation" (Enumeration of "addition", "multipy_base", or "multiply_total") - how to process the amount to modify the attribute. 

### Codecs:
1) Default Codec ("datadriver:default")
  * "effect_type" (Enumeration of "beneficial", "harmful", or "neutral") - which type the effect is. Determines the color of the tooltip entry.
  * "color" (Integer) - color of the potion swirls. Must be integer, not hexadecimal (just use a converter).
  * "is_instant" (Boolean, optional) - whether or not this effect has effects besides the instant one. Defaults to true.
  * "duration_effects" (EffectUpdate Array) - effects that happen every few over a duration of time.
  * "instant_effects" (EffectUpdate Array) - effects that happen once, instantly.
  * "modifiers" (AttirbuteModifer Array) - Entity Attribute modifications to take place when this effect is occuring.

## Potions:
1) Default Codec ("datadriver:default")
  * "name" (String) - used for item translation key and effect texture location
  * "effects" (See following, Array) - effects to be added when potion is consumed:
    1) "effect" (Identifier) - id of the effect,
    2) "duration" (Integer, optional) - length of the effect. Defaults to 0.
    3) "amplifier" (Integer, optional) - amplification to be applied to the effect. Defaults to 0.
    4) "ambient" (Boolean, optional) - who knows? Defaults to false
    5) "show_particles" (Boolean, optional) - whether to show particles. Defaults to true.
    6) "show_icon" (Boolean, optional) - whether to display icon in corner of screen. Defaults to true.

## Fluids:
Info: this creates two fluids, one flowing and one still. They have "flowing" or "still" prepended to their registry names.
1) Default Codec ("datadriver:default")
  * "block" (Identifier) - the fluid block which is for this.
  * "blast_resistance" (Float, optional) - resistance to explosions. Defaults to 100.0F.
  * "tick_rate" (Integer, optional) - how frequently this is ticked. Defaults to 5.
  * "can_have_infinite_source" (Boolean, optional) - whether it can generate infinite sources like water. Defaults to false.
  * "flow_speed" (Integer, optional) - speed at which the fluid spread. Defaults to 4.
  * "decrease_per_block" (Integer, optional) - the number of levels the fluid decreases each block it spreads. Defaults to 1.
  * "bucket", (Identifier) - the bucket (used for pickBlock).
  * "still_texture" (Identifier, optional) - the texture to be used for the still variant. Defaults to the water one.
  * "flowing_texture" (Identifier, optional) - the texture to be used for the flowing variant. Defaults to the water one.
  * "tint" (Integer, optional) - color used to tint texture, best used with greyscale textures.

## Blocks:
TODO

## Items:
TODO

## Render Layers:
These work differently than the rest, used to apply special effects over items, blocks, or fluids, such as the glint overlay, the translucent modifier, or the cutout for blocks with transparent pixels.
* "type" (Enumeration of "block", "item", or "fluid")
* "values" (String Array) - Should be in format of "identifier of thing": "render layer"
The render layers can currently be "solid", "armor_glint", "cutout", "cutout_mipped", "direct_glint", "lines", or "translucent".

## Painting Motives:
Can be used to add custom painting types to the game.
1) Default Codec ("datadriver:default")
  * "height" (Integer) - the height of the painting
  * "width" (Integer) - the width of the painting
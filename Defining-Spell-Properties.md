# Introduction
Spell Properties are defined in a datapack. This allows for servers to alter spells however they please.

## Location
The location of the spell properties file is crucial. It should be located within the `spell_properties` folder under your mods data.

Let's use `incompetent_core:divine_death_blast` as an example:
- The file must be given the same name as the spell, e.g. `divine_death_blast.json`
- The namespace must be the spells namespace, e.g. `incompetent_core`
This should result in the path looking like: `data/incompetent_core/spell_properties/divine_death_blast.json`

# Properties
The spell properties file has multiple parameters that should be specified for the spell to be functional.

## Category
### Example 
```json
"category": "mobility"
```
The category is an optional *string* field. If left unspecified it defaults to `"utility"`

### Uses
- Valid values: See [SpellCategory](https://github.com/Incompetent-Modders/Incompetent-Core/blob/main/src/main/java/com/incompetent_modders/incomp_core/api/json/spell/SpellCategory.java)
- Currently serves no purpose

## Draw Time
### Example
```json
"draw_time": 10
```
Draw Time is an optional *integer* field. If left unspecified it defaults to 0

### Uses
- The value of `draw_time` is the amount of time, in ticks, that it takes to cast the spell.

## Mana Cost
### Example 
```json
"mana_cost": 50.0
```
Mana Cost is an optional *double* field. If left unspecified it defaults to 0.0

### Uses
- The value of `mana_cost` is the amount of mana it takes, by default, to cast the spell.
- The mana cost can be modified through a potion's properties.

## Catalyst
### Example
```json
"catalyst": {
  "count": 1,
  "id": "minecraft:blaze_powder"
}
```
Catalyst is an optional *ItemStack* field. If left unspecified it defaults to ItemStack.EMPTY

### Uses
- If the Catalyst itemstack is not empty, the spell will require the casting player to be holding the catalyst itemstack in their off-hand.
- If the Catalyst has durability, it will be damaged.
- If the Catalyst has the `unbreakable` component, it will not be consumed.
- Else, it will be consumed and the spell will finish casting.

## Class Type
### Example
```json
"class_type": {
  "id": "incompetent_core:test_class"
}
```
OR
```json
"class_type": {
  "tag": "#incompetent_core:incompetent_core/class_type/can_cast_divine_death_blast"
}
```
Class Type is an optional ClassType field. If left unspecified it defaults to `"incompetent_core:none"`

### Uses
- Specifies the Class Type the casting player has to be to cast the spell.
- If set to `"incompetent_core:none"`, any Class Type can cast the spell.

## Species Type
### Example
```json
"species_type": {
  "id": "incompetent_core:zombie"
}
```
OR
```json
"species_type": {
  "tag": "incompetent_core:incompetent_core/species_type/undead"
}
```

Species Type is an optional SpeciesType field. If left unspecified it defaults to `"incompetent_core:human"`

### Uses
- Specifies the Species Type the casting player has to be to cast the spell.
- If set to `"incompetent_core:human"`, any Species Type can cast the spell.

## Spell Result
### Example
```json
"results": {
  "spell_result": {
    "type": "incompetent_core:raycast",
    "function": "incompetent_core:divine_death_blast"
  }
}
```
AND/OR
```json
"results": {
  "function": "incompetent_core:test_spell_function"
}
```

The Spell Result parameter of a spell can contain a `"spell_result"` and/or `"function"` parameter within `"results"`

Only one of each can be present.

SpellResults are added by your mod to execute custom code. See [Spell Results](https://github.com/Incompetent-Modders/Incompetent-Core/wiki/Spell-Results)

### Use
- The Spell Result is executed upon a successful casting of your spell.
- They can execute custom SpellResults or a `.mcfunction`

# Finalised Spell
## Example
```json
{
  "category": "ranged",
  "draw_time": 40,
  "mana_cost": 50.0,
  "class_type": {
    "id": "incompetent_core:test_class"
  },
  "results": {
    "spell_result": {
      "type": "incompetent_core:raycast",
      "function": "incompetent_core:divine_death_blast"
    }
  }
}
```
## Properties
- Category: Ranged
- Draw Time: 40 ticks (2 seconds)
- Mana Cost: 50
- Required Class: "incompetent_core:test_class"
- Required Species: Unspecified (Any)
- Result: Raycast Result (performs a function at the location the player is looking at)
### Function
```mcfunction
summon minecraft:tnt ~ ~ ~ {Fuse: 0}
```
Summons TNT that instantly explodes

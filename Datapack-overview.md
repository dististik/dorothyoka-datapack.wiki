This page acts as an overview for how the general structure of the datapack for Dorothy's MC Expansion.

### Table of Contents

* [Version Numbers](https://github.com/dististik/dorothyoka-datapack/wiki/Datapack-overview#version-numbers)
* [Namspaces](https://github.com/dististik/dorothyoka-datapack/wiki/Datapack-overview#namespaces)

## Version Numbers

Version numbers for our releases do not follow semantic versioning guidelines due to the nature of how the pack is updated. For an easier time of understanding, this is how update versions are handled:

1. Each major update number coincides with a Minecraft: Java Edition major update, seen below.

* __0.xy__ - Minecraft 1.15: Buzzy Bees
* __1.xy__ - Minecraft 1.16: Nether Update
* __2.xy__ - Minecraft 1.17 & 1.18: Caves and Cliffs

2. Each minor update number is composed of two parts appended together without a character separating the two -- a numerical character (or x) and an alphabetical character (or y).

x is incremented each time a major gameplay change is made, such as a new crafting recipe, new advancements, or new or altered loot tables. It is reset to 0 on a major update.

y is incremented each minor adjustment which includes anything from adjusting crafting recipes, implementing an intended gameplay change properly, or fixing otherwise unintended changes. It is reset and removed any time x changes.

Versions will never count backwards, even in the case of reverting changes.

## Namespaces

As of right now, dorothyoka_datapack is composed of three namespaces: `dfc72`, `functions_h`, and `minecraft`. These names were decided on before the pack's source was released publicly, so while two of them may seem very unorthodox they are here to stay as changing them now would go against a core design philosophy.

`dfc72` is where the meat of the datapack is found. It contains all original custom content, even if that content may seem redundant to overwritten material on order to keep everything in the same organized spot. This includes custom advancements, crafting recipes, and loot tables.

`functions_h` is where supplementary content for the datapack is found. This includes utility advancements for crafting recipe unlocks and custom functions that may be called by either of the other two namespaces. Functions intended to be called by the /function command in-game should be placed in the dfc72 namespace.

`minecraft` is where all overwritten vanilla content is found. This is NOT a place to duplicate all existing vanilla data, only data that we want to replace with an alternative. This is where altered loot tables, disabled advancements, and disabled or altered crafting recipes will be found. See Disabling vanilla content for more.
Occasionally, vanilla content conflicts with the ideas the datapack is trying to pursue. Since there's no way to tell Minecraft to just turn off one of it's default datafiles, there instead needs to be a work around. Luckily, we can hide default content from the player by using features open to the rest of the datapack and overriding the `minecraft` namespace using them. Below are the methods this datapack uses currently.

## Disabling advancements

Disabling advancements is extremely straightforward since Minecraft has an advancement criteria that explicitly makes the advancement impossible unless granted by in-game commands. The below is used to replace both advancements in the advancements tab via the pause menu and advancements used to unlock crafting recipes through natural gameplay.

```
{
    "criteria": {
        "xxx": {
            "trigger": "minecraft:impossible"
        }
    }
}
```

## Disabling crafting recipes

The best way we can disable vanilla crafting recipes is by replacing them with recipes that use items unobtainable in survival gameplay. Additionally, we need to override the advancement that unlocks the recipe so that the player doesn't have an unusable recipe in their recipe books.

To avoid crafting recipe conflicts (since technically the game still supports these recipes even if they can't be reached in survival), the new recipes follow a standard. Each recipe is shaped crafting with a constant block in the top left corner (crafting symbol `#`) and blocks taking up crafting symbols `0`, `1`, `2`, `3`, and `4` numerically fill the grid from right to left, bottom to top. Below are the items used for each crafting symbols and the recipes represented by 9 character strings.

|Crafting Symbol |Item |
--- | --- 
|#|minecraft:structure_block|
|0|minecraft:trident|
|1|minecraft:structure_void|
|2|minecraft:bedrock|
|3|minecraft:barrier|
|4|minecraft:budding_amethyst|

|Recipe Shape |Vanilla Recipe |
--- | --- 
|#       0|minecraft:copper_ingot_from_blasting_raw_copper|
|#       1|minecraft:raw_copper_block|
|#       2|minecraft:raw_iron_block|
|#       3|minecraft:raw_iron|
|#       4|minecraft:raw_copper|
|#      00|minecraft:copper_ingot_from_smelting_raw_copper|
|#      01|minecraft:gold_ingot_from_blasting_raw_gold|
|#      02|minecraft:gold_ingot_from_smelting_raw_gold|
|#      03|minecraft:iron_ingot_from_blasting_raw_iron|
|#      04|minecraft:iron_ingot_from_smelting_raw_iron|
|#      10|minecraft:raw_gold|
|#      11|minecraft:raw_gold_block|
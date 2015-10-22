This pages describes the format of the JSON used by NoteBetter.

Here's the configuration file which represents vanilla note blocks:

    {
        "blocks": [
        ],
        "materials": [
            {
              "material_of": "minecraft:stone",
              "sound": "minecraft:note.bd"
            },
            {
              "material_of": "minecraft:sand",
              "sound": "minecraft:note.snare"
            },
            {
              "material_of": "minecraft:glass",
              "sound": "minecraft:note.hat"
            },
            {
              "material_of": "minecraft:planks",
              "sound": "minecraft:note.bassattack"
            }
        ],
        "default": "minecraft:note.harp"
    }

You may omit any of `"blocks"`, `"materials"` or `"default"`, or explicitly set them to `null`.

## Blocks array

The blocks array contains values of the form:

    {
        "block": "minecraft:stone",
        "sound": "minecraft:note.bd"
    }

The `"block"` is the block name. The `"sound"` is the sound to be played, or `null` if you don't want any sound to be played.

## Materials array

The materials array contains values of the form:

    {
        "material_of": "minecraft:stone",
        "sound": "minecraft:note.bd"
    }

The `"material_of"` is a block name from which to retrieve the material. The `"sound"` is the sound to be played, or `null` if you don't want any sound to be played.

For example:

`"minecraft:stone"` has material type "rock", `"minecraft:nether_brick"` also has material type "rock". Assigning the sound `"minecraft:note.bd"` to the material of `"minecraft:stone"` means the block `"minecraft:nether_brick"` also plays `"minecraft:note.bd"`.

## The default sound

The default sound is the sound used when the block isn't on the `"blocks"` array and the material of the block isn't on the `"materials"` array. In vanilla, this is `"minecraft:note.harp"`.

Setting this to `null` makes NoteBetter fall back to vanilla note block handling if it doesn't know what to do.

## Precedence

The order in which NoteBetter will try to match is:

1. Try to match a block. If there is a match, use it.
2. Try to match a material. If there is a match, use it.
3. Fallback to `"default"`. It is recommended that you allow fallback to vanilla handling, so that other mods can add their own custom instruments by changing the vanilla note handling.
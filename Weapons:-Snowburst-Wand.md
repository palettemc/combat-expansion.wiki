The **Snowburst Wand** is a wand that launches a special snowball, which scatters ice around the area on impact.

<table>
    <thead>
        <tr>
            <th colspan=5>Snowburst Wand</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td colspan=5 align="center"><img src="https://github.com/palettemc/combat-expansion/blob/main/wiki-images/snowburst_wand_hd.png" width=25%></img></td>
        </tr>
        <tr>
            <td rowspan=2 width=25%>Type</td>
        </tr>
        <tr>
            <td rowspan=2><a href="https://github.com/palettemc/combat-expansion/wiki/Weapons:-Wands">Wand</a></td>
        </tr>
        <tr>
            <td rowspan=2 width=25%>Ability Damage</td>
        </tr>
        <tr>
            <td rowspan=2>8 (4 <img src="https://github.com/palettemc/combat-expansion/blob/main/wiki-images/heart_icon_hd.png" width=12px></img>)</td>
        </tr>
        <tr>
            <td rowspan=2 width=25%>Effects</td>
        </tr>
        <tr>
            <td rowspan=2>Slowness</td>
        </tr>
        <tr>
            <td rowspan=2 width=25%>Rarity</td>
        </tr>
        <tr>
            <td rowspan=1>Common</td>
        </tr>
    </tbody>
</table>

## Obtaining

### Crafting

The **Snowburst Wand** can be crafted with 2 breeze rods, 2 packed ice, 2 snowballs, and 1 diamond block.

<img width=25% src="https://github.com/palettemc/combat-expansion/blob/main/wiki-images/recipes/snowburst_wand_recipe.png"></img>

## Usage

### Ice Scatter

The **Snowburst Wand**'s only ability is called **Ice Scatter**. This ability deals 8 (4 <img src="https://github.com/palettemc/combat-expansion/blob/main/wiki-images/heart_icon_hd.png" width=12px></img>) damage to all mobs in a 5-block radius.

Upon using the ability, a snowball is thrown where the player is looking. When that snowball collides, it randomly spreads temporary ice blocks in a 5-block radius, which can destroy short and tall grass, saplings, flowers, dead bushes, crops, air blocks, redstone components, pressure plates, buttons, all signs, and all torch variants. These ice blocks melt after 1 to 10 seconds. All mobs that are damaged by the snowball's effect are inflicted with Slowness V for 4 seconds.

**Ice Scatter** has a 20-second cooldown. This ability is also blockable with the use of shields.

<br>
<br>

<img src="https://github.com/palettemc/combat-expansion/blob/main/wiki-images/screenshots/snowburst_wand.png" width=40%></img>

*The ice that has been scattered by the snowball of a **Snowburst Wand***

#### Ice Placement

The **Ice Scatter** ability uses a special method to spread the ice blocks.

When the snowball first lands, an invisible armor stand is spawned for every block in the area of effect of the **Snowburst Wand**'s snowball. These armor stands will each check for the following in order:

- If the armor stand is inside a block, it will move up vertically by one block (This check happens 4 times, allowing the armor stand to scale upwards by 4 blocks in total)
- If the armor stand is still inside a block, it will be removed
- If the armor stand is not inside a block, it has a 50% chance of placing an ice block and, if the first chance succeeds, will have a 33% chance of placing a second ice block above the first one

Then, the armor stands all despawn while leaving behind a marker entity, which is in charge of removing the ice blocks after it is time to do so.

The marker entity will only remove the block it is in if that block is an ice block. For example, if one of the ice blocks is immediately replaced with another block upon the snowball's landing, then the marker entity will not remove that block since it is no longer an ice block.
Combat Expansion comes in with a few commands you can use for any purpose you like.

## Commands

### View all Items

To view all of the items, like weapons, armors, and spawn eggs, type `/function combat_expansion:_all_items` in chat. Doing this will present you with an interactive list of everything to choose from.

### Give an Item

You can type `/function combat_expansion:_give/...` to give yourself an item (replace `...` with the name of the item).

If you are planning on using this command in command blocks, know that the command runs with the "@s" target selector. Meaning if you want to give the nearest player an item, you will need to run `/execute as @p run function combat_expansion:_give/...` instead.

### Reset Weapon Cooldowns

`/function combat_expansion:_reset_cooldowns` will reset all of your weapon cooldowns.

Similar to giving items, this command also runs with the target selector "@s". So, to run this for other players, type `/execute as @p run function combat_expansion:_reset_cooldowns`.

### Spawning Powerful Mobs

[Powerful Mobs](https://github.com/palettemc/combat-expansion/wiki/Powerful-Mobs) can be summoned by typing `/function combat_expansion:_spawn/powerful_[mob]/[level]`.

`[mob]` is replaced with the name of the mob that you are trying to summon. It can be any of the following:
- `zombie`
- `husk`
- `drowned`
- `skeleton`
- `stray`
- `bogged`
- `piglin`
- `piglin_brute`
- `zombified_piglin`
- `wither_skeleton`
- `vindicator`
- `evoker`

`level` can be any of the following:
- `auto` - sets the Powerful Mob's level based on the player's playtime
- `lvl1` - set the level to level 1
- `lvl2` - set the level to level 2
- `lvl3` - set the level to level 3
- `lvl4` - set the level to level 4
- `lvl5` - set the level to level 5

Here is an example of the command being used to summon a level 3 Powerful Vindicator:

```
/function combat_expansion:_spawn/powerful_vindicator/lvl3
```

## Warnings

Please **do not** use any other commands that are not listed here. They may behave unexpectedly and may break the data pack.
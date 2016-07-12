# Complex Items

Want to include something complicated in your trades? Spawn eggs are currently the only example on this page, but other complex items may come as they are requested or the plugin improves. Open up your favorite trade tree and let's get started.

### Spawn Eggs

Let's say you want your butcher to sell chicken spawn eggs. The material you should use for this is `monster_egg`.

```
butcher:
  tier1:
    trade1:
      result:
        material: monster_egg
        spawns: chicken
```

Notice the new `spawns` field? You can put any Minecraft entity in there. A list of possible types can be found in the [Spigot EntityType Docs](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html), if you're stuck trying to find the one you want. 

Now our butcher will sell one chicken spawn egg. But what if you want more?

```
    ...
      result:
        material: monster_egg
        spawns: chicken
        min: 2
        max: 5
      ...
```

You can fill out the rest of the trade as you would normally. Have fun spawning chickens, slimes, or mooshrooms as it may be.

### Potions

Potions have their own tiny tree to define what effect they have, whether they're extended, and whether they're upgraded.

```
cleric:
  tier1:
    trade1:
      result:
        material: potion
        potion:
          type: speed
          extended: true
          upgraded: false
```

The material for regular potions is `potion`, while the material for splash potions is `splash potion`. Then, a new `potion` tree should be added under the material to define the effects. A list of valid potion types can be found in [Spigot's PotionType Docs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionType.html). If you set `extended` to `true`, the potion will last longer. If you set `upgraded` to `true`, the potion will be stronger. You can leave either of those out if you're not using them. Note that a potion can't be extended and upgraded at the same time.
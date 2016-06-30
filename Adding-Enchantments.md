# Adding Enchantments

Adding enchantments is just as easy as constructing the trades. Let's try it out on a cleric, since they're the only ones who appear with that purple coat.

## Adding Random Enchantments

You can generate random enchantments similar to how vanilla Minecraft generates random enchantments for trade items. CustomVillageTrades will automatically pick some out that work with the item and don't conflict with each other.

```
cleric:
  tier1:
    trade1:
      result:
        material: gold_spade
        enchantment:
          level: 15
          allow_treasure: false
      ingredient1:
        material: currency
```

There are only two fields to set, `level` and `allow_treasure`. The higher the `level`, the higher chance you'll get multiple strong enchantments. This `level` roughly correspond to the levels required by an enchanting table.

In vanilla Minecraft, tools are usually generated with enchantment levels around 16 and books are generated with a level up to 30. Only books are generated with treasure enchantments. However, since these are your trades, you can put whatever you like.

### Automatic pricing for enchanted books

You can add an automatic, random price to books that are randomly generated. Just change the first ingredient to auto, like so:

```
  ...
    trade1:
      result:
        material: enchanted_book
        enchantment:
          allow_treasure: true
      ingredient1: auto
      ingredient2: book
```

## Writing Your Own Enchantments

If you want more control over what enchantments are generated, you can write out the specifics yourself. Number enchantments on items the same way you would number tiers and trades. (e.g. enchant1, enchant2...)

### Enchantment type

```
    ...
      result:
        material: gold_spade
        enchantment:
          enchant1:
            type: silk_touch
      ingredient1:
        ...
```

The `type` of the enchantment represents what effect it will have. You could set this to any type you like, or set it to `random` for it to be randomly generated each time. Many enchantments are named differently from how they look in vanilla Minecraft, so be sure to check the Spigot API's [Enchantment Docs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html).

If you include enchantments of random `type`, it's a good idea to put them _after_ any enchantments with specific `type`. That ensures any random enchantments generated won't conflict with the others on the item.

### Enchantment Level

```
    ...
      result:
        material: gold_spade
        enchantment:
          enchant1:
            type: durability
            level: 3
      ingredient1:
        ...
```

Enchantment `level` for specified enchantments is the actual level the enchantment will be, such as Unbreaking **III** or Bane of Anthropods **V**. You can set `level` to a positive number, or set it to `random` for it to be randomly generated for this enchantment.
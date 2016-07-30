# Writing Trades

With CustomVillageTrades, you can write a few new trades into villagers' trade lists, replace the entire list, or erase it altogether. This article will show you how to write in any number of new trades. Open `config.yml` in CustomVillageTrades' folder in your server plugins to get started. After making any changes, you can use `/cvt reload` to load them into your server.

## Global Settings

### allow_vanilla_trades

If you set `allow_vanilla_trades` to `true`, any villager or trade tier with a value of `default` will be ignored, and trades will be generated normally by Minecraft. Any custom trades you write will be added along with each villager's vanilla trades. 

If you set `allow_vanilla_trades` to `false`, Minecraft's trade generation will be canceled. Any villager or trade tier with a value of `default` will be populated with vanilla trades. A villager or trade tier with a value of `none` will not generate any trades. Villagers will only get the trades you write into their trade trees.

### currency

`currency` is the currency used for all trades, vanilla and custom. Anywhere you write `currency` as a material in a trade tier, it will be replaced by the material you set here. By default it is `emerald`, but you can change it to any material you like. Check [Spigot API's Material Docs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) for a list of valid materials.

### overwrite-unknown-villagers

`overwrite-unknown-villagers` can only be set in the main config file. If you set it to `true`, _all_ villagers will have their trades reset to the first tier of their trade tree when the plugin first learns about them. This is useful for getting rid of unwanted vanilla trades that existing villagers may have before you install the plugin. However, it may not always give existing villagers all the new trades they should have. Use with caution.

### acquire and replenish

`acquire` represents how many uses trades will have when a villager first gets them. By default, a trade can be used 7 times before it becomes locked and must be replenished by trading something different. `replenish` represents how many uses a trade will be restocked with when that happens. You can set them either to a positive number or a positive range with `min` and `max`. 

```
acquire: 1
replenish:
  min: 2
  max: 10
```

### override_vanilla_acquire

If you set `override_vanilla_acquire` to `true`, even default minecraft trades will match the number of uses you set in `acquire`. If you set it to `false`, vanilla trades will get their default 7 uses. 

## The Trade Tree

To give you an idea of what a complete trade tree looks like, here's an example of what a cleric's vanilla trades look like.

```
cleric:
  tier1:
    trade1:
      result:
        material: currency
      ingredient1:
        material: rotten_flesh
        min: 36
        max: 40
    trade2:
      result:
        material: currency
      ingredient1:
        material: gold_ingot
        min: 8
        max: 10
  tier2:
    trade1:
      result:
        material: redstone
        min: 1
        max: 4
      ingredient1:
        material: currency
    trade2:
      result:
        material: ink_sack
        min: 1
        max: 2
        data: 4
      ingredient1:
        material: currency
  tier3:
    trade1:
      result:
        material: glowstone
        min: 1
        max: 3
      ingredient1:
        material: currency
    trade2:
      result:
        material: ender_pearl
      ingredient1:
        material: currency
        min: 4
        max: 7
  tier4:
    trade1:
      result:
        material: exp_bottle
      ingredient1:
        material: currency
        min: 3
        max: 11
```

You'll notice that every villager profession is divided into trade tiers, which are divided into individual trades, which are further divided into the result and the ingredients. If this all looks intimidating, don't worry, because we'll go through it piece by piece.

## Writing a new trade

### Getting Started

Let's make a new trade list for our clerics. If you have a brand new `config.yml`, their trade list right now probably looks really short.

```
cleric: default
```

Let's expand that a little and add our first tier & trade.

```
cleric:
  tier1:
    trade1:
      result:
      ingredient1:
```

Every trade has a `result` and one or two `ingredients`. The `result` is what the villager offers your players, and the `ingredients` are what the players give to the villager in exchange. 

### Materials 

Let's make a trade that allows your players to buy sea lanterns from clerics.

```
cleric:
  tier1:
    trade1:
      result:
        material: sea_lantern
      ingredient1:
        material: currency
```

The `material` is the type of each item in the trade. Here, `currency` is shorthand for whatever you've set as the currency for your villagers earlier in `config.yml`. Some of the materials in the Spigot API are named differently from what you've seen in Minecraft, so check their [Materials Doc](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) if you're not sure or you're getting errors. For more complicated items like spawn eggs, check the [Complex Items](https://github.com/alfalfascout/CustomVillageTrades/wiki/Complex-Items) page.

### Amount

Now, one sea lantern simply isn't enough. Let's make it so clerics sell somewhere between 4 and 6 lanterns.

```
cleric:
  tier1:
    trade1:
      result:
        material: sea_lantern
        min: 4
        max: 6
      ingredient1:
        material: currency
```

6 lanterns for one piece of currency sounds like a bargain to me. `min` represents the least the trade might have of that item, and `max` represents the most it might have. To make an item that's always the same amount, just make `min` and `max` the same number. Or, if there's only one of the item, you can leave out `min` and `max` if you want.

### Data Values

Let's add another trade. This time, we'll take a look at `data` values. Start by adding a golden axe as a result and raw fish and dirt as ingredients.

```
cleric:
  tier1:
    trade1:
      ...
    trade2:
      result:
        material: gold_axe
      ingredient1:
        material: raw_fish
      ingredient2:
        material: dirt
```

So far it looks like you'll trade a fish and a block of dirt for this golden axe. Now, try adding these `data` values.

```
cleric:
  tier1:
    trade1:
      ...
    trade2:
      result:
        material: gold_axe
        data: 18
      ingredient1:
        material: raw_fish
        data: 3
      ingredient2:
        material: dirt
        data: 2
```

Now if you view the trade, our golden axe is pretty weathered. And the price the villager asks is nothing short of a pufferfish and podzol. 

For tools, the `data` value represents how much damage they've taken. For other items, the `data` value indicates a variation. If you can't find the material you want in [Spigot's Materials Doc](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html), try checking the Minecraft Wiki to see if it's a variant of another item. [Dyes](http://minecraft.gamepedia.com/Dye#Data_values), for example.

### Name and Lore

You can add custom names and lore to your items in much the same way as data values.

```
    trade3:
      result:
        material: golden_apple
        name: appaloosa
        lore: not a real horse,just an apple
      ingredient1:
        material: clay_brick
```

You can name each item with the `name` field. You can use the `lore` field similarly, with commas (`,`) to create new lines. Now our cleric will sell an apple masquerading as a horse.

### Acquire less or more

You can give any trade its own number or range of uses when it's generated.

```
    trade4:
      result:
        material: magma_cream
      ingredient1:
        material: nether_brick_item
      acquire: 500
```

With `acquire`, we can give our cleric a nearly unlimited nether item exchange program. Or, we could give a trade only one use to start with, for a particularly stingy shop. You can also use `min` and `max` values if you'd like a more varied number. If you don't put a value in `acquire`, it will use the default value for the current world.

### More tiers, more trades

Making another tier is very similar to making another trade. Call it `tier2`, start over from `trade1`, and continue in that fashion until you've added as many trades & tiers as you like.

```
cleric:
  tier1:
    ...
  tier2:
    trade1:
      result: 
        material: currency
        min: 16
        max: 16
      ingredient1:
        material: egg
        min: 1
        max: 2
```

Now you've got one weird cleric, who buys eggs and sells golden apples in exchange for bricks. But it was all in the pursuit of knowledge. Remember to do `/cvt reload` to see the effect of your changes ingame!

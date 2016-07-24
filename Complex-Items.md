# Complex Items

Want to include something complicated in your trades? Spawn eggs are currently the only example on this page, but other complex items may come as they are requested or the plugin improves. Open up your favorite trade tree and let's get started.

## Items without `make` commands

These items can easily be written without a make command, only having a few extra values.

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

The material for regular potions is `potion`, while the material for splash potions is `splash_potion`. Then, a new `potion` tree should be added under the material to define the effects. A list of valid potion types can be found in [Spigot's PotionType Docs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionType.html). If you set `extended` to `true`, the potion will last longer. If you set `upgraded` to `true`, the potion will be stronger. You can leave either of those out if you're not using them. Note that a potion can't be extended and upgraded at the same time.

## Items with `make` commands

All of these items should have a separate yml file for their contents. You could write them out by hand, but it's much easier to use their `/cvt make` command. To do this, craft the item in minecraft, hold it in your hand, and do `/cvt make` to create a file based on the item. Now you can use it in trade trees.

### Fireworks

Both firework rockets (`firework`) and firework stars (`firework_charge`) have the `make` command `/cvt make firework`. Once your firework file is made, you can reference it like so in the configuration:

```
  ...
    trade1:
      result:
        material: firework
        firework: firework.yml
      ...
```

Below is a complete tree for a firework rocket. A complete tree for a firework star is very similar, except that it only contains the values for one effect. 

```
power: 2
effects:
  effect1:
    flicker: false
    trail: false
    colors:
    - pink
    - ==: Color
      RED: 222
      BLUE: 42
      GREEN: 207
    fade-colors:
    - ==: Color
      RED: 0
      BLUE: 255
      GREEN: 0
    type: BALL
```

Here, `power` stands for the rocket's flight duration. Vanilla minecraft usually places this number between 1 and 3. Each `effect` has values for `flicker`, `trail`, `colors`, and `type`, but `fade-colors` is optional.

`flicker` and `trail` should be set to either `true` or `false`, depending on whether you want the rocket to shimmer as it burns out (`flicker`) and/or trail outwards from the initial explosion (`trail`). `type` refers to the shape of the explosion. You can see a list of possible types in the [Spigot FireworkEffect.Type Docs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/FireworkEffect.Type.html). Each listed color could be a [DyeColor](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html) name (`red` for example) or a `==: Color` with a list of RBG values listed below it. Either one is fine.

### Banners

Banners have the make command `/cvt make banner`. Once your banner file is made, you can reference it like so in the configuration:

```
  ...
    trade1:
      result:
        material: banner
        banner: banner.yml
      ...
```

A complete banner.yml might look something like this: 

```
base:
  color: white
pattern1:
  type: stripe_top
  color: blue
pattern2:
  type: stripe_right
  color: blue
pattern3:
  type: half_horizontal_mirror
  color: white
pattern4:
  type: stripe_middle
  color: blue
pattern5:
  type: square_bottom_left
  color: blue
pattern6:
  type: border
  color: white
```

The `base` and the `patterns` use the same `color` list, [DyeColor](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html). Each `pattern` should also have a `type` from [Spigot's PatternType Docs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/banner/PatternType.html). 

### Written and Writeable Books

Both written books (`written_book`) and writeable books (`book_and_quill`) share the `make` command `/cvt make book`. Once your book file is made, you can reference it in the config like this:

```
  ...
    trade1:
      result:
        material: written_book
        book: book.yml
      ...
```

A complete book file can be really long, considering 50 pages are available. But you only need to concern yourself with a few values.

```
title: Lorem Ipsum
author: Anonymous
status: copy_of_original
pages:
    page1: Lorem ipsum dolor sit amet...
```

The `title` is the title of the book. The `author` is the name of the author. The `status` refers to the book's [Generation](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/meta/BookMeta.Generation.html), that is, whether it's a copy or the original. The pages are long and complicated and I recommend you look to the [Minecraft Wiki](http://minecraft.gamepedia.com/Formatting_codes) for advice on editing them.
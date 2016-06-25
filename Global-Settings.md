# Global Settings

There are a few settings at the beginning of `config.yml` that affect all trades and plugin behavior.

### allow_vanilla_trades

If you set `allow_vanilla_trades` to `true`, any villager or trade tier with a value of `default` will be ignored, and trades will be generated normally by Minecraft. Any custom trades you write will be added along with each villager's vanilla trades. 

If you set `allow_vanilla_trades` to `false`, Minecraft's trade generation will be canceled. Any villager or trade tier with a value of `default` will be populated with vanilla trades. A villager or trade tier with a value of `none` will not generate any trades. Villagers will only get the trades you write into their trade trees.

### currency

`currency` is the currency used for all trades, vanilla and custom. Anywhere you write `currency` as a material in a trade tier, it will be replaced by the material you set here. By default it is `emerald`, but you can change it to any material you like. Check [Spigot API's Material Docs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) for a list of valid materials.
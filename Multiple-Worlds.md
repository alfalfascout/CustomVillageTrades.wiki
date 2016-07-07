# Multiple Worlds

Do you want different trades to be available in the overworld and the nether? Do you use a plugin that gives you an entire multiverse, and want to make each trading experience unique? Do you want to say "no" to trading in the end? You can do all of those things. Let's start in `config.yml`.

## The World Tree

If you've started the plugin before, your world tree might look something like this:

```
worlds:
    world: config.yml
    world_nether: config.yml
    world_the_end: config.yml
```

The plugin automatically takes your list of worlds and sets them to get their trades from `config.yml` when you first run it. This is the section that you modify when you want to tell your plugin what trade list to load for what world. You can use `/cvt reload` to load your new settings after you make changes.

### Different trades, please

To use a different trade tree for one of your worlds, just change the file name in the world tree. The plugin will automatically generate a file for you to modify next time you start your server or run `/cvt reload`. 

```
worlds:
    world: config.yml
    world_nether: nether.yml
    world_the_end: config.yml
```

Here we created `nether.yml` for the nether. When you reload the plugin and open up `nether.yml`, you should find the default trade tree, ready for you to customize.

### No trades, please

If you don't want villagers to trade in a world, change the world value to `none`.

```
worlds:
    world: config.yml
    world_nether: nether.yml
    world_the_end: none
```

Now villagers won't generate trades in the end. The economical struggles between villagers and endermen are over.

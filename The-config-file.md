SpellCastr uses a configuration file to save all sorts of settings, such as the
spells and items you create and what they do.

This configuration file can be found in your server's `plugins/SpellCastr/`
directory, it is called `config.yml`.

--------------------------------------------------------------------------------

# Example config.yml

Here's an example `config.yml` file:

```yml
item:
  mjolnir:
    name: "Mjølnir"
    item:
      id: "iron_shovel"
    crafting:
      - ["iron_block", "iron_ingot", "iron_block"]
      - ["air", "wooden_stick", "air"]
      - ["air", "wooden_stick", "air"]
    binds:
      - "lightning"
spell:
  lightning:
    display: "LIGHTNING STRIKE"
    scripts:
      - script: "summon_at_target"
        options:
          entities:
            - id: "lightning_strike"
          damage:
            amount: 10
            areaOfEffect: 2
```

The above file defines one item called mjolnir, and binds it to the lightning
spell, also defined in that file.  Because the item is only bound to one spell
left-clicking automatically uses that spell.

--------------------------------------------------------------------------------



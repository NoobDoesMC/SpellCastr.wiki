SpellCastr uses a configuration file to save all sorts of settings, such as the
spells and items you create and what they do.

This configuration file can be found in your server's `plugins/SpellCastr/`
directory, it is called `config.yml`.

--------------------------------------------------------------------------------

 - [Example config.yml](#example-configyml)
 - [Syntax](#syntax)
 - [Items](#items)
    - [Identifying items](#identifying-items)
    - [Naming items](#naming-items)

--------------------------------------------------------------------------------

# Example config.yml

Here's an example `config.yml` file:

```yml
items:
  mjolnir:
    display: Mjølnir
    item:
      id: iron_shovel
    crafting:
      - [iron_block, iron_ingot, iron_block]
      - [air, wooden_stick, air]
      - [air, wooden_stick, air]
    binds:
      - lightning
spells:
  lightning:
    display: LIGHTNING STRIKE
    scripts:
      - script: summon_at_target
        options:
          entities:
            - id: lightning_strike
          damage:
            amount: 10
            areaOfEffect: 2
```

The above file defines one item called mjolnir, and binds it to the lightning
spell, also defined in that file.  Because the item is only bound to one spell
left-clicking automatically uses that spell.

--------------------------------------------------------------------------------

# Syntax

The `config.yml` file is written in a data-storage language called
[YAML](http://yaml.org/).

YAML's main data structure is called an associative array; this just means that
data is stored in a `key: value` form, where a key is a word (like `name`) and
a value is the piece of data that is stored in that key (e.g. the string
`Mjølnir`.)

Keys can also store another associative array! When this happens, whitespace
indentation is used to separate the inner associative array from the outer one.
SpellCastr uses an indentation of two spaces:

```yml
foodReviews:
  spaghetti: 4
  curry: 5
  broccoli: 1
```

Another useful data format is the list. Lists can either use a hyphen
character, `-`, and be written with one item-per-line, or they can include
items between square brackets, `[]`:

```yml
blocks:
  - obsidian
  - diamond_ore

tools: [bucket, diamond_hoe]
```

--------------------------------------------------------------------------------

# Items

SpellCastr's `config.yml` stores all the definitions for custom items, and
server admins can create custom items by either using the in-game commands that
SpellCastr provides or by editing the `config.yml` file by hand.

The below section aims to be a comprehensive overview of how items are stored
and how they can be created within the `config.yml` file.

## Identifying items

So that SpellCastr can tell items apart, items must be given a unique identifier
that will be used when making changes to or otherwise interacting with it.

Luckily for us, this identifier is just a word, which means that you should give
your items descriptive identifiers. For example, if you wanted to create a
magic staff, a good identifier would be `magic_staff`.

There aren't any restrictions on what you can make the identifier, as long as it
isn't already the identifier of another item or spell.

However, to make sure that you can use the in-game commands with the item, and
to be stylistically consistent, we recommend you stick to the following rules:

 - item identifiers should not contain spaces
 - you should only use lowercase letters
 - use underscores (`_`) to separate words
 - avoid using numbers and any type of quote mark

| Bad item id    | Good item id |
|----------------|--------------|
| wand1          | bronze_wand  |
| wand2          | silver_wand  |
| Wizard's staff | wizard_staff |

In the configuration file, SpellCastr looks for item identifiers within the
`items` associative array.

This means that item identifiers should be given as keys like this:

```yml
items:
  bronze_wand: # some stuff about the bronze wand item
  silver_wand: # ditto for this interesting silver wand
  golden_wand: # wow, I never actually noticed that 'bronze', 'silver' and
               # 'golden' were the same length
```

`items` is a top-level associative array within the configuration file, and the
code snippet above contains three item identifiers which can be used to define
custom items.

## Naming items

The item's identifier does not in any way affect the users of the item, they can
never see it.

One of the things that they will be able to see though is the item's name, this
is the value that will be displayed to the user when they switch to the item in
their hotbar or when they hover over it in their inventories.

Therefore, the item's name should be as descriptive as possible, and you can add
as many embellishments as you want. Here's an example config file which includes
an item and its display name:

```yml
items:
  fire_wand:
    display: &4The Wand of the Phoenix&r
```

Notice that the name is allowed to use ampersand formatting, these `&`-letter
codes are the same ones used by many other plugins and can be used to style the
item's name in a variety of different ways.

## Setting vanilla item

Of course, servers can't currently introduce new items into the game (however,
it's possible to create the illusion of new items through clever usage of
resource packs and item metadata.)

Because this plugin isn't able to create a new in-game item for you custom item,
you, as a user, have to specify the item that you want to represent the custom
item.

The vanilla item you choose is only used for the physical item it provides, by
setting data values, damage values, and other metadata you can customise it
however you want.

You use the `item` associative array to set all information related to the
item's vanilla representation:

```yml
items:
  gold_axe:
    name: Golden axe
    item:
      id: gold_axe
      enchantments:
```


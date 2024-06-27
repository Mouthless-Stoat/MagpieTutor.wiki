Query provide a [Scryfall](https://scryfall.com) like search syntax for Inscryption card. You can combine multiple keyword together to narrow down your search.

<!-- omit in toc -->
# How to Use
Instead of the card name you will have to put in the search query like how you would in Scryfall search box.

To add a keyword to the search query, you need to input the following format: `[keyword]:[value]` (no space between them) or `[keyword]:"[value with multiple words]"`. The casing does not matter

Ex:
- `sigil:airborne` will add a `sigil` keyword with value `airborne` into the search query. Full command `q[[sigil:airborne]]`. `sigil` is the keyword and `airborne` is the keyword value
- `health:5 power:<7` will add a `health` keyword with value `5` and a `power` keyword with value `<7` into the search query. Full command `q[[health:5 power:<7]]`
- `sigil:"Touch of Death"` and `sigil:"touch of death"` do the same thing adding. Full command `q[[sigil:"touch of death"]]`. `sigil` is the keyword and `touch of death` is the keyword value. `touch of death` is in double quote (`"`) because it have multiple word and contain space. Always add double quote if you are unsure if you should or not.

A list of all available keywords can be found [here](https://github.com/Mouthless-Stoat/MagpieTutor/wiki/Query#Syntax). If you are still confuse take a look at [scryfall syntax guide](https://scryfall.com/docs/syntax) as query syntax and function identical to it.

<!-- omit in toc -->
# Syntax 
All about the query syntax. Keyword list and their uses can be found here.

- [Sigil](#sigil)
- [Sigil Effect](#sigil-effect)
- [Description](#description)
- [Resource Cost](#resource-cost)
- [Converted Resource Cost](#converted-resource-cost)
- [Resource Type](#resource-type)
  - [Possible Value](#possible-value)
- [Temple](#temple)
  - [Possible Value](#possible-value-1)
- [Tribe](#tribe)
- [Trait](#trait)
- [Rarity](#rarity)
  - [Possible Value](#possible-value-2)
- [Health](#health)
- [Power](#power)
- [Mox Color](#mox-color)
  - [Possible Value](#possible-value-3)
- [Nicknames](#nicknames)


## Sigil
**keyword**: `s` or `sigil`

Filter to include a specific sigil.

Ex:
- `q[[s:airborne]]`: Card with the `Airborne`
- `q[[s:"touch of death" s:sentry]]`: Card with `Touch of Death` and `Sentry`

## Sigil Effect
**keyword**: `e` or `effect`

Filter to include a specific word or phase in sigil effect.

Ex:
- `q[[e:"When a card bearing this sigil is played"]]`: Card with `When a card bearing this sigil is played` in their sigil effect

## Description
**keyword**: `d` or `description`

Filter to include a specific word or phase in description.

Ex:
- `q[[d:"nerf"]]`: Cards with `nerf` in their description

## Resource Cost
**keyword**: `rc` or `resourcecost`

Filter to include a certain resource cost. The resource cost of a card is the amount of each resource cost (Mox's rc is the amount of mox needed, a blue is 1, blue and green is 2, etc.). Can use `>`, `>=`, etc. to search.

Ex:
- `q[[rc:3]]`: Cards with exactly 3 rc (3 blood, 3 bone, etc.).
- `q[[rc:>4]]`: Cards with more than 4 rc.

## Converted Resource Cost
**keyword**: `crc` or `convertedresourcecost`

Filter to include a certain converted resource cost (same as cmc in magic). The resource cost of a card is the total amount of each resource cost combine (Mox's crc is the amount of mox needed, a blue is 1, blue and green is 2, etc.). Can use `>`, `>=`, etc. to search.

Ex:
- A card that cost `1 blood` and `2 bone` will have a crc of `3` (`1 + 2`).
- A card that cost `blue` and `green` and `4 energy` will have a crc of `6` (`1 + 1 + 4`).
- `q[[crc:4]]`: Cards with exactly 4 crc.
- `q[[crc:<6]]`: Cards with less than 6 crc.


## Resource Type
**keyword**: `rt` or `resourcetype`

Filter to include a certain resource type.

Possible type: All the card cost type (`blood`, `bone`, etc. `shattered` included), and all short version (Starting character of name. `b`, `o`, etc. `bone` character is `o`)

Ex:
- `q[[rt:blood]]`: Cards that cost `blood`.
- `q[[rt:o]]`: Cards that cost `bone`.

### Possible Value
Full list of possible value:
- `blood`, `b`: Blood cost
- `bone`, `u`: Bone cost
- `energy`, `e`: Energy cost
- `mox`, `m`: Mox cost
- `shattered`, `s`: Shattered cost
  
## Temple
**keyword**: `t` or `temple`

Filter to include a certain temple (augmented specific).

Possible temple: all scrybe name (`beast`, `undead`, etc.) and all short version (Starting character of name. `b`, `u`, etc.)

Ex:
- `q[[t:beast]]`: Cards that is part of the `Beast` temple.
- `q[[t:m]]`: Cards that is part of the `Magick` temple.

### Possible Value
Full list of possible value:
- `beast`, `b`: Beast temple
- `undead`, `u`: Undead temple
- `technology`, `tech`, `t`: Technology temple
- `magick`, `m`: Magick temple

## Tribe
**keyword**: `tb` or `tribe`

Filter to include a certain tribe.

Ex:
- `q[[tb:ghost]]`: Cards that is part of the `Ghost` tribe.

## Trait
**keyword**: `tr` or `trait`

Filter to include a certain trait.

Ex:
- `q[[tr:unhittable]]`: Cards with the `Unhittable` trait.

## Rarity
**keyword**: `r` or `rarity`

Filter for rarity/tier.

Possible rarity: Possible value: base game rarity
(`common`, `rare`), custom rarity (`uncommon`, `talk`, `side` etc.) and all short version (all the starting character. `c`, `u`, etc.)

Ex:
- `q[[r:c]]`: Cards with common rarity
- `q[[r:uncommon]]`: Cards with uncommon rarity

### Possible Value
Full list of possible value:
- `common`, `c`: Common rarity
- `uncommon`, `u`: Uncommon rarity
- `rare`, `r`: Rare rarity
- `talk`, `t`: Talking rarity
- `side`, `s`: Side Deck rarity

## Health
**keyword**: `h` or `health`

Filter to include a certain health. Can use `>`, `>=`, etc. to search.

Ex:
- `q[[h:5]]`: Cards with exactly 5 healths.
- `q[[h:>=7]]`: Cards with 7 or more healths:

## Power
**keyword**: `p` or `power`

Filter to include a certain power. Can use `>`, `>=`, etc. to search.

Ex:
- `q[[p:2]]`: Cards with exactly 2 power.
- `q[[p:<9]]`: Cards with 9 or more power:

## Mox Color
**keyword**: `c` or `color`

Filter to include a specific mox color.

Possible color: all full color name (`green`, `orange`, etc.), all full gem name (`emerald`, `ruby`, etc. `prism` included) and all short version (Starting character of name. `g`, `o`, `e`, `r`, etc.)

Ex:
- `q[[c:green]]`: Cards that is `green` or cost the green mox (`Emerald`)
- `q[[c:ruby]]`: Cards that is `orange` or cost the orange mox (`Ruby`)
- `q[[c:s]]`: Cards that is `blue` or cost the orange mox (`Sapphire`)

### Possible Value
Full list of possible value:
- `green`, `emerald`, `g`, `e`: Green/Emerald mox color
- `orange`, `ruby`, `o`, `r`: Orange/Ruby mox color
- `blue`, `sapphire`, `b`, `s`: Blue/Sapphire mox color
- `colorless`, `prism`, `c`, `p`: Colorless/Prism mox color

## Nicknames
**keyword**: `is`

There nickname for a few shortcut and special card type:
- `vanilla` will give card with no sigils.
- `tank` will give card that have more than 5 health (card that can survive ebot).
- `square` will give card with power = health.
- `glass` will give card with more power than health (glass canon).
- `reflected` will give card with square and glass stat (for mirror removable).

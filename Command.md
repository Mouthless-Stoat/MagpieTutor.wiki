- [Draft Command](#draft-command)
  - [Argument](#argument)
  - [Note](#note)
- [Set Code Command](#set-code-command)
- [Deck Sim Command](#deck-sim-command)
  - [Argument](#argument-1)
  - [Note](#note-1)
- [Tunnel Status Command](#tunnel-status-command)
  - [Note](#note-2)
- [Color Text Command](#color-text-command)
  - [Color Tag](#color-tag)
  - [Note](#note-3)
- [Guess the Card Command](#guess-the-card-command)
  - [Normal](#normal)
    - [Argument](#argument-2)
    - [Note](#note-4)
  - [Scramble](#scramble)
    - [Argument](#argument-3)
    - [Note](#note-5)
- [Retry Command](#retry-command)
  - [Argument](#argument-4)
- [Poll](#poll)
  - [Argument](#argument-5)

# Draft Command
Draft a deck by opening pack

## Argument
- `set`: Which set you want to draft from (You cannot choose multiple set)
- `size`: The final deck side or how many pack you want to open

## Note
- You cannot undo selection. 
- Once you have max a card out (can no longer legally add it into the deck) you will be given a wild card.
- Wild can be use to trade in any common card
- When you can no longer obtain a rarity or run out of card in a rarity it will turn into a lower rarity (rare > uncommon, etc.)

# Set Code Command
Show the set code and modifier code that you can use to search.

More info about [set code](https://github.com/Mouthless-Stoat/MagpieTutor/wiki/Searching#set-code) and [modifier code](https://github.com/Mouthless-Stoat/MagpieTutor/wiki/Searching#modifier-code)

# Deck Sim Command
Simulate deck draw for whatever reason

## Argument
- `deck-file`: The deck file you want to simulate
- `deck-list`: The deck list you want to simulate. Card separate by commas (",")
- `detail`: Show more detail about the deck like card draw percentage, which card are left, etc

## Note
- Select `End` if you stop using it

# Tunnel Status Command
Current Status of tunnel

## Note
The tunnel is check by sending a request to the [website](http://localtunnel.me). It may not be accurate because my laptop may not reach the website [check it yourself just to be sure](https://isitdownorjust.me/localtunnel-me/).

# Color Text Command
Generate a color text thing for discord

## Color Tag
- \$$g: Make the text after this tag gray
- \$$r: Make the text after this tag red
- \$$e: Make the text after this tag green
- \$$y: Make the text after this tag yellow
- \$$b: Make the text after this tag blue
- \$$p: Make the text after this tag pink
- \$$c: Make the text after this tag cyan
- \$$w: Make the text after this tag white

- \$$1: Make the background of the text after this tag Firefly Dark Blue
- \$$2: Make the background of the text after this tag Orange
- \$$3: Make the background of the text after this tag Marble Blue
- \$$4: Make the background of the text after this tag Greyish Turquoise
- \$$5: Make the background of the text after this tag Gray
- \$$6: Make the background of the text after this tag Indigo
- \$$7: Make the background of the text after this tag Light Gray
- \$$8: Make the background of the text after this tag White

- \$$l: Bold the text after this tag
- \$$u: Underline the text after this tag

- \$$0: Reset everything

## Note
If you want to see what the color look like or how this command work in the background check out this [guide](https://gist.github.com/kkrypt0nn/a02506f3712ff2d1c8ca7c9e0aed7c06)

# Guess the Card Command

## Normal
Send part of a card and you can guess it

### Argument
- `set`: The set where magpie pull the card from
- `difficulty`: Optional if you already choose `size`. The size of each difficulty is as follow:
  - `Easy`: 50%
  - `Normal`: 35%
  - `Hard`: 25%
  - `VERY FUCKING HARD`: 12%
- `size`: Optional if you already choose `difficulty`. The percentage of the portrait for the crop region.

### Note
If both `difficulty` and `size` are selected `difficulty` will overwrite the `size`.

## Scramble
Send the card scramble

### Argument
- `set`: The set where magpie pull the card from
- `difficulty`: Optional if you already choose `size`. The size of each difficulty is as follow:
  - `Easy`: 20 pieces (3 cols and 2 rows)
  - `Normal`: 15 pieces (5 cols and 3 rows)
  - `Hard`: 35 pieces (7 cols and 5 rows)
  - `Very Hard`: 63 pieces (9 cols and 7 rows)
  - `IMPOSSIBLE`: 1148 pieces (scramble every pixel)
- `size`: Optional if you already choose `difficulty`. The cols and rows you want. Cols go first then rows follow with a comma in between

### Note
If both `difficulty` and `size` are selected `difficulty` will overwrite the `size`.

Example on size: `6,5` will have 6 cols and 3 rows

# Retry Command
Magpie will look at a message again in case you edit or mess up.

## Argument
- `id`: Id of the message can access by using Developer mode and click `Copy ID` on message.

# Poll
Start a poll with a time limit.

## Argument
- `question`: The poll question.
- `option`: The poll option separate by commas.
- `time`: How long should the poll run for
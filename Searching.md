# How to use
You can wrap card name in double bracket (`[[]]`) to tell magpie to search for a card. The name casing does not matter and the output will be the same. Magpie support fuzzy match, if a name matches 40% and more with the search term the card will be selected.

Ex: 
- `[[salmon]]` will tell magpie to search for Salmon in the default set (Default set is chosen by the server's Admin, Owner, etc.).
- `[[Stoat]]` and `[[stoat]]` will both tell magpie to search for Stoat. The casing does not matter.
- `[[horkall]]` will tell magpie to search for Hrokkall. Magpie will fetch card as long as the search term is close enough.

Including a code before the double bracket will modify the search. [Set code](https://github.com/Mouthless-Stoat/MagpieTutor/wiki/Searching#set-code) will change the set Magpie is searching in, [modifier code](https://github.com/Mouthless-Stoat/MagpieTutor/wiki/Searching#modifier-code) code will change the search function and output. 

Set Code will alway be the last 3 character of the search (`pcete` have `ete` as the set code and `pc` as the modifier). If the set code is not valid it will be ignore and treated as modifier code instead (`co` have no set code and `co` as the modifier code). If no set code is found or invalid the default will be use. Modifier code is place in front of set code and can be stack together to add up their effect.

Ex:
- `ete[[coyote]]` will tell magpie to search for Coyote in the latest version of IMF Eternal.
- `c[[ouroboros]]` will tell magpie to search for Ouroboros in the default set and compact the output.
- `caug[[ruby mox]]` will tell magpie to search for Ruby Mox in the Augmented set and compact the output
- `pcoegg[[Kingfisher]]` will tell magpie to search for Kingfisher in the latest version of Mr.Egg Goofy without portrait, modification(Some card info is modified for display) and compact the output

# Set Code
Current set code available to use:

- `com`: Search for card in the latest [IMF Comp](https://github.com/107zxz/inscr-onln-ruleset/blob/main/eternal.json) ruleset
- `ete`: Search for card in the latest [IMF Eternal](https://github.com/107zxz/inscr-onln-ruleset/blob/main/eternal.json) ruleset
- `van`: Search for card in the base game card pool.
- `egg`: Search for card in the latest [Mr.Egg Goofy](https://github.com/senor-huevo/Mr.Egg-s-Goofy/blob/main/Mr.Egg's%20Goofy.json) ruleset
- `aug`: Search for card in the latest Augmented version on the [spreadsheet](https://docs.google.com/spreadsheets/d/1tvTXSsFDK5xAVALQPdDPJOitBufJE6UB_MN4q5nbLXk/edit#gid=0)
- `red`: Search for card in the latest [Redux version](https://github.com/UwUMacaroniTime/inscr_onln_redux)

One special case is the magic set which isn't a set but act like one.
- `m`: Search Magic the Gathering Card

# Modifier Code
You can add modifier code in front of your set code to change how the search work and the search output

- `o`: Some card are modified this will change it to the un-alter version.
- `c`: Remove sigil description among other thing to save space.
- `p`: Remove the portrait attachment, will make searching way faster (**90-99% latency reduction**)
- `s`: Search for sigils instead of card
- `` ` ``: Skip this search
- `q`: Search for cards using Scryfall like syntax. More info [here](https://github.com/Mouthless-Stoat/MagpieTutor/wiki/Query)
- `j`: Request json version of card data

# Portrait cache
As of v1.3 magpie cache images (save a pregenerated copy) so it doesn't have to generate a new one every time. If you know that a card art has change but magpie still pull up the old one consider using the `Remove cache` button.

When you press `Remove Cache` button you will have to enter the card name (case insensitive but must be exact. This does not have fuzzy match) and the internal card set. You can see the internal set name below:

- `competitive`
- `eternal`
- `vanilla`
- `mr.egg`
- `augmented`
- `redux`

If you do everything correctly magpie will reply with `Cache removed` this should hopefully remove the saved image and you can press `Retry` to update it.
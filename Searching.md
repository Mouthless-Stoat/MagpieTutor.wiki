All About the searching functionality of Magpie

# How to use
You can wrap card name in double bracket (`[[]]`) to tell magpie to search for a card. The name casing does not matter and the output will be the same. Magpie support fuzzy match, if a name matches 40% and more with the search term the card will be selected.

Ex: 
- `[[salmon]]` will tell magpie to search for Salmon in the default set (Default set is chosen by the server's Admin, Owner, etc.).
- `[[Stoat]]` and `[[stoat]]` will both tell magpie to search for Stoat. The casing does not matter.
- `[[horkall]]` will tell magpie to search for Hrokkall. Magpie will fetch card as long as the search term is close enough.

Including a code before the double bracket will modify the search. [Set code](https://github.com/Mouthless-Stoat/MagpieTutor/wiki/Searching#set-code) will change the set Magpie is searching in, [modifier code](https://github.com/Mouthless-Stoat/MagpieTutor/wiki/Searching#modifier-code) code will change the search function and output. 

Set Code can not be stack, the first set code to appear will be choose. Modifier code is place in front of set code and can be stack together to add up the effect.

Ex:
- `e[[coyote]]` will tell magpie to search for Coyote in the latest version of IMF Eternal.
- `.e[[stoat]]` will tell magpie to search for Stoat on the latest version of IMF Comp. The `.` come before `e` so `.` will be choose.
- `c[[ouroboros]]` will tell magpie to search for Ouroboros in the default set and compact the output.
- `pcog[[Kingfisher]]` will tell magpie to search for Kingfisher in the latest version of Mr.Egg Goofy without portrait, modification(Some card info is modified) and compact the output

# Set Code
Current set code available to use:

- `.`: Search for card in the latest [IMF Comp](https://github.com/107zxz/inscr-onln-ruleset/blob/main/eternal.json) ruleset
- `e`: Search for card in the latest [IMF Eternal](https://github.com/107zxz/inscr-onln-ruleset/blob/main/eternal.json) ruleset
- `v`: Search for card in the latest [IMF Vanilla](https://github.com/107zxz/inscr-onln-ruleset/blob/main/vanilla.json) ruleset
- `g`: Search for card in the latest [Mr.Egg Goofy](https://github.com/senor-huevo/Mr.Egg-s-Goofy/blob/main/Mr.Egg's%20Goofy.json) ruleset
- `a`: Search for card in the latest Augmented version on the [spreadsheet](https://docs.google.com/spreadsheets/d/1tvTXSsFDK5xAVALQPdDPJOitBufJE6UB_MN4q5nbLXk/edit#gid=0)
- `r`: Search for card in the latest [Redux version](https://github.com/UwUMacaroniTime/inscr_onln_redux)
- `m`: Search Magic the Gathering Card

# Modifier Code
You can add modifier code in front of your set code to change how the search work and the search output

- `o`: Some card are modified this will change it to the un-alter version.
- `c`: Remove sigil description among other thing to save space.
- `p`: Remove the portrait attachment, will make searching way faster (**90-99% latency reduction**)
- `s`: Search for sigils instead of card
- `` ` ``: Skip this search
- `q`: Search for cards using Scryfall like syntax. More info [here](https://github.com/Mouthless-Stoat/MagpieTutor/wiki/Query)

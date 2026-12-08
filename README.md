# Dungeon Draw

A poker-based dungeon roguelite in a single HTML file. Build poker hands to fight monsters, gamble in town, and clear ten floors of events.

## Play

Open `index.html` in a browser. Everything (art, cards and code) is embedded in that one file.

To host it, turn on GitHub Pages for this repository (Settings → Pages → deploy from the `main` branch). The game is then served at `https://aenexyz.github.io/DungeonCards/`.

## Saving and offline play

- Your run saves automatically in the browser on that device, including the floor, HP, gold, items and the current fight. Reopening the page offers to continue.
- Soul stones, altar upgrades and card designs are kept across runs.
- The ↻ button at the top starts a new game (soul stones and upgrades are kept).
- When served over the web (for example GitHub Pages), `sw.js` caches the game so it opens without an internet connection after the first visit. Fonts fall back to Georgia when offline.

## Trinkets

A chest in the starting room holds one random trinket per run: Brass Watch, Owl Trinket, Silver Ring, Copper Locket or Smooth Gem.

## Card backs

The Soul Altar sells illustrated card backs for 10 soul stones each.

## Merchant

After each floor boss, a wandering merchant sells soul roulette pulls, a demon drug and healing potions. From there you can descend, or pay 50 gold to return to town with your gold, shop, and continue on the next floor. Gold you carry is lost if you die.

## Poker

The Gambler's Temple has a Gamble button: play fixed-limit Texas hold'em against two AI regulars, using your gold as your stack.

## Dungeon events

Monster art for most enemies and bosses. Monsters, hooded enchanter, mimic chests, runed lock boxes, higher or lower, red or black, number patterns, card recall, the Master Lock, potion merchant, mythical temple, slot machine, mirror vault, Make 24, follow the card, memory match, Reach 21, Russian roulette, suit survival, gold, traps and quiet rooms.

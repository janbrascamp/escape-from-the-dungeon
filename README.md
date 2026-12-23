# Escape from the Dungeon

A first-person dungeon crawler that runs in the browser, in five levels. Every run generates new levels.

1. **The Dungeon.** You wake in a cell with nothing but your fists. Fight through skeletons, zombies, spiders and snakes, pick up better weapons, then beat the Warden, take his key and walk out through the gate into the night.
2. **The Temple.** Recaptured, you wake behind bars in a desert temple, weapons gone. Two armored skeleton guards with bats stand outside the bars; find the rusty dagger in the straw, fight them through the bars, grab the keys from the one who carries them and unlock the cell. Every level 1 monster is here too, plus mummies and wind lords, and the Lizard Warlord guards the way out.
3. **The Pirate Ship.** Caught again, you wake in the brig of a pirate ship, guarded the same way. Below deck: the level 2 monsters (no mummies) plus pirates and zombie pirates; a ladder at the back of the hold leads up to the deck. On the open deck you can see the sea all around; only the captain and the sea monster are up there. A chest at the bow always holds a pistol, the captain waits at the stern, and while you're on deck a sea monster keeps rising out of the water to strike at you. Beat the captain and take the rowboat at the stern.
4. **The Volcano.** The rowboat lands you in a cell of black rock, guarded the same way. Among the lava pools and lavafalls: magma skeletons, magma zombies, minotaurs, and the zombies, skeletons, spiders, snakes and wind lords you know. Two groups of knights roam here and fight the monsters. The Lava Lizard guards the way out.
5. **The Castle.** The last cell, guarded by two skeleton knights. Zombie knights, demons and zombie demons join skeletons, zombies, spiders, snakes, magma monsters, minotaurs and two groups of knights. Cerberus prowls deep inside, and can be tamed. Bows and crossbows lie around. The rooms and corridors run inside the castle walls, in a ring around an open square; you start in the ring, and two passages on the far side lead into the square, where the Fire Dragon waits under the evening sky. The way out is the gate tunnel on its east side.

## Monsters

| Monster | Carries | How it fights |
| --- | --- | --- |
| Skeleton | sword | raises the sword, then slashes; heavy hits can interrupt the swing; falls apart when killed |
| Zombie | spear and shield | slow, long reach; its shield blocks most of a hit from the front, except while it is thrusting, or against a mace |
| Spider | – | fast, often in pairs; leaps at you from a few meters away |
| Snake | – | lies coiled in rooms and corridors; quick bite that poisons you |
| The Warden (level 1 boss) | flaming sword, the gate key | slashes and slams the floor in a ring of fire (watch the glow on the floor); at half health he calls two skeleton guards |
| Skeleton guard (level 2) | bat, chest plate | guards the cell; the armor halves your damage (a mace does better) and fists do nothing; one carries the cell keys |
| Mummy (level 2) | – | slow and heavy, hard to knock back; grabs with both arms |
| Wind lord (level 2) | – | always four per temple, spread over its three deepest rooms, so you meet them late; a floating skull and ribcage in a red tornado; throws exploding rocks from a distance, and up close spins at you: no damage, but it hurls you far back. Killing one gives you its power (see below) |
| Pirate (level 3) | sword, tricorne hat | fast and aggressive |
| Zombie pirate (level 3) | rusty dagger, tricorne hat | slow, stabs |
| Sea monster (level 3) | – | rises from the sea beside the ship while you're on deck, marks a spot on the deck, then strikes there (damage and knockback); its head rests on the deck for a moment afterwards, and that's when melee weapons can reach it |
| The Captain (level 3 boss) | sword, pistol, big hat | slashes up close and shoots from a distance: a red glint means he's aiming, so step aside. At half health he calls two pirates |
| Magma skeleton (level 4) | sword | fights like a skeleton, but its burning skin hurts you (5) whenever it runs into you; a shield doesn't stop that |
| Magma zombie (level 4) | spear and shield | fights like a zombie, with the same burning skin |
| Minotaur (level 4) | club | big, tough, hits very hard, hard to knock back |
| Knight (levels 4 and 5) | axe or sword | come in two groups of 3 to 10 per level. They fight the monsters, and the monsters fight back; a knight leaves you alone unless you hit him |
| The Lava Lizard (level 4 boss) | full armor, flaming sword, the gate key | slashes and slams like the Warden, with the same burning skin as the magma monsters; angrier at half health |
| Skeleton knight (level 5) | sword, full armor | guards the cell; the armor halves your damage |
| Zombie knight (level 5) | axe, rusty armor | slow, tough, hits hard |
| Demon (level 5) | shield, and a sword or a crossbow | fast; the crossbow ones keep their distance and shoot (step aside or block); the shield stops most hits from the front |
| Zombie demon (level 5) | axe | slow; always drops its meat |
| Cerberus (level 5) | – | one per castle, fast, bites hard. Go up to him with zombie demon meat and press E: he's tamed, follows you and attacks whatever you attack. You can't hurt him, but monsters can |
| Fire Dragon (level 5 boss) | the castle key | bites; breathes fire (each burn costs 5-10% of your full health; run around it, or put a pillar between you); breathes smoke that hides everything for a while; calls small cyclopes and trolls with clubs, at most three at a time |
| The Lizard Warlord (level 2 boss) | armor, flaming sword, the gate key | fights like the Warden and raises mummies from the sand, at most two at a time |

## Weapons

You start with fists. Weapons lie on the floor, and monsters drop theirs: skeletons drop swords, zombies drop spears and shields, the Warden drops the flaming sword. You carry up to four (fists included); picking up a fifth swaps it for the one in your hand.

| Weapon | Damage | Reach | Notes |
| --- | --- | --- | --- |
| Fists | 5 | short | |
| Rusty Dagger | 8 | short | fast; one lies in your cell |
| Club | 13 | medium | |
| Sword | 17 | medium | |
| Mace | 20 | medium | crushes through shields |
| Axe | 24 | medium | slow |
| Spear | 15 | long | narrow thrust |
| Flaming Sword | 34 | medium | sets monsters on fire |
| Bow | 20 | long range | level 5: arrows fly in a slight arc |
| Crossbow | 40 | long range | level 5: faster, straighter bolts, slow to reload |
| Pistol | 30 | long range | level 3: in the chest at the bow (or dropped by the captain); shoots where you aim, slow to reload; masts and cannons block shots |
| Shield | – | – | hold right mouse or F to block most damage from the front |
| Armor | – | – | levels 4 and 5: 10% less damage from burning skin; from a knight you beat yourself, or rarely (15%) from a cell guard |

Healing potions (Q to drink, up to 5) heal 40 and cure poison.

**Rock throw.** Kill a wind lord and you take its power: R throws an exploding rock where you aim. It arcs, blows up on the first monster, wall or floor it hits, and hurts and knocks back every monster within about 2.5 m (around 25–30 damage, straight through shields). It never hurts you. Cooldown 2.5 s, shown in the bottom bar.

## Controls

| Action | Keys |
| --- | --- |
| Move / run | W A S D, Shift |
| Look | mouse (or arrow keys) |
| Attack | left click or Space |
| Block | right click or F (with a shield) |
| Pick up / open chest / climb ladder / feed Cerberus | E |
| Switch weapon | 1–4 or mouse wheel |
| Drink potion | Q |
| Throw exploding rock | R (after killing a wind lord) |
| Map | M |
| Pause | Esc or P |

## How it's made

Everything (graphics, monsters, sounds, level generator) lives in `index.html`; there is no build step. It uses [three.js](https://threejs.org) from a CDN for the 3D. Models are built from simple shapes, textures are drawn in code, and all sounds are synthesized with Web Audio.

Each level is generated from a seed: rooms are placed on a 44×44 grid, joined by corridors, with your cell in one corner and the boss hall in the other. The only way out is the gated corridor behind the boss; the generator rejects any layout where you could get around the gate (or, in the temple, out of the cell). Monster mix depends on how deep a room is: snakes and spiders near the start, tougher monsters further in. The temple has its own sandstone walls with carved glyphs, columns, braziers, urns and sarcophagi.

URL options: `?level=2` starts in the temple `?level=3` on the pirate ship, `?level=4` in the volcano and `?level=5` in the castle (the title screen links to all of them), `?seed=123` plays a fixed layout. `?debug=1` exposes `window.__dg` (teleport, god mode, spawn items, run the simulation faster) for testing.

Made by Jan Brascamp.

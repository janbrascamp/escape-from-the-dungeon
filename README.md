# Escape from the Dungeon

A first-person dungeon crawler that runs in the browser, in two levels. Every run generates new levels.

1. **The Dungeon.** You wake in a cell with nothing but your fists. Fight through skeletons, zombies, spiders and snakes, pick up better weapons, then beat the Warden, take his key and walk out through the gate into the night.
2. **The Temple.** Recaptured, you wake behind bars in a desert temple, weapons gone. Two armored skeleton guards with bats stand outside the bars; find the rusty dagger in the straw, fight them through the bars, grab the keys from the one who carries them and unlock the cell. Every level 1 monster is here too, plus mummies and wind lords, and the Lizard Warlord guards the way out.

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
| Wind lord (level 2, rare) | – | at most two per temple, only in its deeper half (about a third of temples have none); a floating skull and ribcage in a red tornado; throws exploding rocks from a distance, and up close spins at you: no damage, but it hurls you far back. Killing one gives you its power (see below) |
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
| Shield | – | – | hold right mouse or F to block most damage from the front |

Healing potions (Q to drink, up to 5) heal 40 and cure poison.

**Rock throw.** Kill a wind lord and you take its power: R throws an exploding rock where you aim. It arcs, blows up on the first monster, wall or floor it hits, and hurts and knocks back every monster within about 2.5 m (around 25–30 damage, straight through shields). It never hurts you. Cooldown 2.5 s, shown in the bottom bar.

## Controls

| Action | Keys |
| --- | --- |
| Move / run | W A S D, Shift |
| Look | mouse (or arrow keys) |
| Attack | left click or Space |
| Block | right click or F (with a shield) |
| Pick up | E |
| Switch weapon | 1–4 or mouse wheel |
| Drink potion | Q |
| Throw exploding rock | R (after killing a wind lord) |
| Map | M |
| Pause | Esc or P |

## How it's made

Everything (graphics, monsters, sounds, level generator) lives in `index.html`; there is no build step. It uses [three.js](https://threejs.org) from a CDN for the 3D. Models are built from simple shapes, textures are drawn in code, and all sounds are synthesized with Web Audio.

Each level is generated from a seed: rooms are placed on a 44×44 grid, joined by corridors, with your cell in one corner and the boss hall in the other. The only way out is the gated corridor behind the boss; the generator rejects any layout where you could get around the gate (or, in the temple, out of the cell). Monster mix depends on how deep a room is: snakes and spiders near the start, tougher monsters further in. The temple has its own sandstone walls with carved glyphs, columns, braziers, urns and sarcophagi.

URL options: `?level=2` starts in the temple (the title screen also has a link for it), `?seed=123` plays a fixed layout. `?debug=1` exposes `window.__dg` (teleport, god mode, spawn items, run the simulation faster) for testing.

Made by Jan Brascamp.

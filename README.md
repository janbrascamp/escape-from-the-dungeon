# Escape from the Dungeon

A first-person dungeon crawler that runs in the browser. You wake in a cell with nothing but your fists. Fight through skeletons, zombies, spiders and snakes, pick up better weapons, then beat the Warden, take his key and walk out through the gate into the night. Every run is a new dungeon.

## Monsters

| Monster | Carries | How it fights |
| --- | --- | --- |
| Skeleton | sword | raises the sword, then slashes; heavy hits can interrupt the swing; falls apart when killed |
| Zombie | spear and shield | slow, long reach; its shield blocks most of a hit from the front, except while it is thrusting, or against a mace |
| Spider | – | fast, often in pairs; leaps at you from a few meters away |
| Snake | – | lies coiled in rooms and corridors; quick bite that poisons you |
| The Warden (boss) | flaming sword, the gate key | slashes and slams the floor in a ring of fire (watch the glow on the floor); at half health he calls two skeleton guards |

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
| Map | M |
| Pause | Esc or P |

## How it's made

Everything (graphics, monsters, sounds, level generator) lives in `index.html`; there is no build step. It uses [three.js](https://threejs.org) from a CDN for the 3D. Models are built from simple shapes, textures are drawn in code, and all sounds are synthesized with Web Audio.

The dungeon is generated from a seed: rooms are placed on a 44×44 grid, joined by corridors, with your cell in one corner and the Warden's hall in the other. The only way out is the gated corridor behind the Warden; the generator rejects any layout where you could get around the gate. Monster mix depends on how deep a room is: snakes and spiders near the start, more skeletons and zombies further in.

URL options: `?seed=123` plays a fixed dungeon. `?debug=1` exposes `window.__dg` (teleport, god mode, spawn items, run the simulation faster) for testing.

Made by Jan Brascamp.

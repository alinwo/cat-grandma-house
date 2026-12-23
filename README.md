# I Am a Cat · Grandma's House

**English** · [简体中文](README.zh.md)

A single-file HTML5 Canvas game made for my kid. You play a ginger cat called 橘小满 (Ju Xiaoman) who explores Grandma's house, sniffs around, climbs the cat tree, walks the street outside — and survives two very uninvited sieges.

Everything is inside one `index.html`: **no external images, no external audio, no build step**. All characters, furniture and scenery are drawn with Canvas primitives; all sound effects and music are synthesized live with WebAudio.

▶ **Play now:** https://alinwo.github.io/cat-grandma-house/ (or download `index.html` and open it in any modern browser)

![Living room](screenshots/01-living-room.png)

## Controls

| Key | Action |
|---|---|
| `W A S D` / arrow keys | Walk |
| `Shift` | Run |
| `E` | Interact — sniff, nudge, press, talk; hold `E` at the cat tree to climb to the top, press `E` again to jump down |
| `A` | Claw attack (hits zombies and bandits in front of you) |
| `Space` | Meow |
| `M` | Music on / off |

In siege mode the left-hand `A` moves to `←` so that `A` is free for the claw.

## What is in the house

- **Ground floor** — living room (TV, sofa, rug, ball of yarn), kitchen, hall and stairs
- **Upstairs** — bedroom, safe from everything that comes through the front door
- **Yard** — guard dog 大黄, an old tree, a water vat, the gate to the street
- **The street outside** — pedestrians walk past and disappear off-screen, and there is a neighbour's house across the road
- **38 little things to find**, plus a hunger / energy / mood panel for the cat

![The street](screenshots/02-street.png)

## Two sieges

Press the red button on the right. Whatever you press turns into a **Reset** button; pressing Reset puts everything back the way it was.

**Zombie crisis** — a horde pounds on the front door. The door cracks in six stages, then breaks, and *all 44* zombies flood into the ground floor at once. Upstairs is completely safe: they cannot follow you up, and they never walk through walls or furniture. Each zombie has 3 HP and a small health bar; three claw hits put it down.

![Zombie siege](screenshots/03-zombie-siege.png)

**Bandits** — nine bandits with sticks come over the fence for Grandma. The guard dog goes after them and bites hard; Grandma can be knocked down (and gets back up on Reset). You can join in with the claw or just stay out of it — bandits never chase or hurt the cat.

![Bandits in the yard](screenshots/04-bandits-yard.png)
![Grandma down](screenshots/05-grandma-down.png)

The two modes are mutually exclusive: starting one quietly ends the other.

## Design notes

- The cat is always drawn four-legged, crawling — no floating or upright cat.
- No death, no failure screen, no blood: this is a kid's game. Getting caught just means the cat is shoved around.
- Doors, walls, stairs and furniture all have collision, and enemies path around them.
- Zombies and bandits enter the house only through the real doorways.

## Tech

| | |
|---|---|
| File | `index.html`, ~4,400 lines, 180 KB |
| Dependencies | none |
| Art | Canvas 2D primitives, no sprite sheets |
| Audio | WebAudio synthesis (SFX bus + music bus, compressor, 104 / 152 BPM themes) |
| Build | none — open the file |

## License

MIT. Take it, remix it, give it to your own kids.

---

Made for one small boy who wanted a cat that could climb to the top of the cat tree.

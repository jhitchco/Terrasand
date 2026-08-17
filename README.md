# TERRASAND

A 2D pixel mining sandbox where the interesting part is that you are not the one doing the work.

**▶ Play it: https://jhitchco.github.io/Terrasand/**

Single HTML file, no build step, no dependencies, no install. Runs on a laptop, phone, tablet, or
school Chromebook.

| | |
| --- | --- |
| [`/`](https://jhitchco.github.io/Terrasand/) | Landing page — send this link to people |
| [`/play/`](https://jhitchco.github.io/Terrasand/play/) | The playable prototype |
| [`/brief/`](https://jhitchco.github.io/Terrasand/brief/) | The design brief — 12 mechanics, three game framings, build plan |

---

## The idea

In Terraria the fun is in your hands: you swing, you dig, you build. Hand that to a crew and you
become a spectator — so the fun has to move somewhere else. It moves into **the gap between what
you asked for and what actually happened.**

Every crew member has a **trait** that changes how they hear an order, and they tell you what they
think you meant *before* they act. Give Tobin and Mira the same order on the same copper seam:

- **Tobin** (Curious) takes the whole seam, then wanders off to look at something
- **Mira** (Literal) looks at where you pointed and says *"You pointed at one rock. So: one rock."*

If the bubble comes up red, they've misheard you — press **R** to rephrase. That fixes the order
*and* permanently raises that crew member's clarity and trust, so they get better at understanding
you over a session.

## Controls

| Key | Does |
| --- | --- |
| `A` / `D` | Walk &nbsp;·&nbsp; `W` or `Space` to jump |
| Left click | Use tool — mine, swing, place |
| Right click | Give the selected crew member the current order |
| `1`–`6` | Switch tool |
| `Q` | Cycle order type &nbsp;·&nbsp; `Tab` cycles crew |
| `G` | Give the order to everyone at once |
| `R` | Rephrase a misunderstood order |
| `H` | Help |

## The crew

| Name | Trait | Behaviour |
| --- | --- | --- |
| Mira | Literal | Does exactly what you point at, nothing more |
| Tobin | Curious | Finishes, then wanders off to look at something |
| Kell | Brave | Charges anything hostile, never runs |
| Hob | Greedy | Abandons the job for shinier ore (hire for 5 gold) |
| Pip | Skittish | Fast, but bolts from the dark and from fights |

## Rules worth knowing

- **The crew work near you.** An order more than ~30 tiles away gets refused out loud. When their
  hands are full they walk over and hand you the ore — stay close and the loop runs itself.
- **They will not cut through planks.** Stone rooms they tunnel straight through; plank rooms they
  route around. That's the protect-your-base primitive.
- **A starting pick can't bite iron.** Forge the Iron Pick at the camp flag (12 copper), and upgrade
  a crew member's pick there too (8 iron).

## Where to change things

Everything is in `play/index.html` — about 1,300 lines of plain JavaScript on a canvas.

| Look for | What it controls |
| --- | --- |
| `TILE` | The tile table. `hard` is the pick power needed to break it — that one number is the entire tool-progression system. |
| `TRAITS` / `VOICE` | Trait definitions and every line of dialogue, as pure data. **Start here** — adding lines is the cheapest way to make the game feel alive, and needs no code. |
| `issueOrder()` | Where an order passes through a trait and becomes an action, including the misinterpretation rolls. The heart of the game. |
| `findPath()` | Dijkstra over the tile grid where rock is passable at a price: air costs 1, a diggable tile costs `2 + hardness*3`, anything their pick can't bite is a wall. So a route through stone gets chosen only when it genuinely beats walking around. |
| `genWorld()` | Terrain, caves, ore veins. Veins are drawn as short wandering brush strokes, so a seam is a fat connected blob — which is what makes the SEAM order satisfying. |

## Not built yet

Journals each crew member writes that you read the next morning; per-minion fog of war; map
knowledge inherited from the dead; combat stances and shouts; ghost blueprints; and asymmetric
co-op where one player is the Hero and the other is the Foreman. All in
[the design brief](https://jhitchco.github.io/Terrasand/brief/).

---

Prototype 0.1. Built to argue with.

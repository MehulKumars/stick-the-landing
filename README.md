# Stick the Landing

Flick the frog. It sticks where it lands. Reach the flower.

You're a tree frog. Pull back and let go, like a catapult, and the frog flies in an arc and sticks to whatever it lands on: the ground, a wall, the underside of a branch. Every level has one goal, the flower, and a par to beat. Fewer hops is better.

It's played on a flat plane and drawn as a small 3D scene with Three.js, made to run inside a Reddit post on Devvit.

**Status: a prototype.** The rules and 15 levels are done and playable in a browser on your own machine. The Reddit side isn't connected yet: the server code here still belongs to an earlier game, [Siesta](https://github.com/MehulKumars/siesta-town). It hasn't been tried on a real phone.

## What's in a level

| | |
| --- | --- |
| Bark | The frog sticks where it touches, at any angle |
| Wet stone, bamboo | Too slick to hold. It bounces, or slides to a stop on top |
| Mushroom | Throws the frog straight out from the middle of its cap |
| Web | Catches the frog in mid-air. From there it can hop in any direction |
| Thorns, water | Back to the last perch, and the hop still counts |
| Flower | Touch the ring round it and the level is won |

Three stars at par or better, two within two hops of par, one for finishing. The levels come in three tiers of five: Sprout, Sapling and Canopy.

## Every level can be won

A solver searches the hops from every perch for the shortest route, and a test checks that each level has one and that its par is the solver's own hop count. The physics runs in fixed steps, so the same hops always land in the same place and a run can be replayed exactly.

## Work on it

Needs Node 24 or newer.

```
npm install
npm run test:unit     # rules, levels and solver
npm run test:types
npm run build
```

The rules are in `src/shared/leap`, the 3D scene in `src/client/stage.ts` and the frog in `src/client/frog.ts`. The full design is in [docs/04-GAME-SPEC.md](docs/04-GAME-SPEC.md).

## Licence

[BSD-3-Clause](LICENSE)

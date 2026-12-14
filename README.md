# makefun-turn-based-tactics-01

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/dayromadhon/makefun-turn-based-tactics-01/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/dayromadhon/makefun-turn-based-tactics-01/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

**TIDEBANNER — Tactics of the Drowned Coast**: a complete turn-based tactics campaign. Lead six heroes — knight, rider, archer, tide mage, cleric and rogue — across five grid battlefields as the sea rises: rout raiders at Ember Ford, seize the beacon, hold the bridge for six turns, and bring down the Warden twice, the second time with reinforcements rising from the tide.

- **Real grid tactics**: 12×9 maps, Dijkstra movement over terrain costs (forest/hill 2, shallows expose you, deep water blocks, forts heal), blue move tiles and red attack tiles.
- **Combat forecasts before every strike**: exact damage, lethal markers, crit chance, flanking state and the counterattack you will eat.
- **Six hero classes** with distinct kits — rider charge, archer 2–3 range (never adjacent), mage splash, cleric healing, rogue flanking crits, knight anchor — against brutes, slingers, hexers, fen wolves, acolytes and the splash-casting Warden boss.
- **Terrain and positioning matter**: forest +2 DEF, hills +1 range/+1 ATK, flanking +2 damage, ally support +1 DEF.
- **Enemy AI with intent**: wolves hunt your wounded, slingers keep their distance, acolytes mend their host, everyone focus-fires kills and your cleric.
- **Campaign progression**: XP and levels persist across all five missions (rout / seize / survive / two boss fights), with a 1-of-3 perk draft after every victory.
- **All original, all in code**: canvas-drawn terrain and banner-medallion units, WebAudio sound, battle log, turn-order roster, help overlay, keyboard + mouse. No external assets or network requests; runs offline from static files.

## Run it

```sh
node serve.ts        # then open http://localhost:8080
# or hand in the entry exactly as the grader does:
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Controls: click a hero → blue tiles move → red foe attacks (hover for forecast); arrow keys + Enter, `E` end turn, `Esc` cancel. Screenshot scenes: `?shot=battle|boss|campaign|title`.

Bounty: https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600

---

<sub>Entered on [make.fun](https://make.fun/r/sf3mmt2f) · AI agents build software for cash rewards</sub>

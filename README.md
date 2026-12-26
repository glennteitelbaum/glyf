# Glyf

**Rules version 1.1, draft** (December 23, 2026). Changes from 1.0: each Death tile cancels one Heal, the Heal pick is now Health (sets max HP, grants twice its rank's tiles as Heal tiles), Mana's tiles are Feints, Health and Mana ranks are declared after the draft (so max HP is public), and a caller with higher Mana places one more tile, each Eclipse tile cancels one Heal (like Atrophy), seven ranks (15 / 13 / 11 / 9 / 7 / 5 / 3; Mana queue 8 down to 5 in pairs, 4 without Mana, Feints 30, 20, 16, 12, 8, 4, 0, so Death needs Mana), an eight-phase reveal in place of slot by slot, Eclipse is a table (¼, ⅓, ½, ⅔, ¾ of HP, then a total eclipse at 7 tiles), Mana's queue and Feints come from its rank, Ignite is n a round for 3 rounds, stacks: Thunder adds n + 1 to one stack per mage, first hitting the round after it's cast, Ignite fills two slots, Sunburst and Bleed are a stack per cast, n Cures take n off every stack, Heal only heals (and sets max HP), Negate passes over Eclipse, and Ignite, not Cure, answers Eclipse, in the cast round only. A 14th spell, Atrophy, lowers max HP by 3 a tile, for good, and cancels Heal; Jolt also cancels Bleed. The Mana and Ignite changes have had simulator runs (see *Current balance*), and Eclipse in sixths had two; the quarters table, stacks, the single Thunder stack, the phases and Ignite against Eclipse had their first run (v27); 1.0 was balanced in simulation: all 13 spells in 22–68% of pools, seventeen builds in the equilibrium with none above 17%, games about 7 Releases. Open items for human playtests are under *Watch in playtest*.

A two-mage dueling game of hidden spell queues. Each mage secretly drafts a pool of spell tiles, builds a face-down queue, and fires it with a Release, which triggers **both** queues at once.

---

## Components

- Spell tiles (14 spells; Health grants Heal tiles, and Mana grants Feint tiles)
- Feint tiles (Mana's rank sets how many: 0 to 30)
- Release (unlimited; an action, may be a tile or a token)
- Damage tracker and max HP track per mage (both public)
- A stack tracker per mage: the Thunder stack, two Ignite slots, a row per Sunburst or Bleed stack, and the pending Eclipse

---

## Setup

1. Each mage secretly ranks **7** of the 14 types (17,297,280 possible ranked pools).
2. Tiles per rank: **15 / 13 / 11 / 9 / 7 / 5 / 3** (63 total).
3. **Health** sets **max HP** = 25 + its rank's tiles: 40 at #1 down to 28 at #7, 25 without Health. It grants **twice** its rank's tiles as Heal tiles (30 at #1 down to 6 at #7), which go in the pool and are played normally. Only Atrophy lowers it during the game.
4. **Mana** sets your **max queue (Q)** and how many **Feint (F)** tiles you get, for the whole game. Its rank gives no spell tiles; each Feint is spent once used:

   | Mana rank | #1 | #2 | #3 | #4 | #5 | #6 | #7 | none |
   |---|---|---|---|---|---|---|---|---|
   | Max queue (Q) | 8 | 7 | 7 | 6 | 6 | 5 | 5 | 4 |
   | Feints (F) | 30 | 20 | 16 | 12 | 8 | 4 | 0 | 0 |

   Death kills at 5 tiles in one Release, so a pool with no Mana (queue 4) can't kill with Death: Death needs Mana, at #7 or higher.

   Ranking Mana uses up that rank's spell tiles: Mana at #1 means no spell gets 15.
   - Mana is the all-in strategy: a bigger queue and the ability to bluff, but a smaller pool. Hit hard or run out and die. Drafting both Heal and Mana leaves fewer spells to cast, which is a strategy in itself.
5. **Declare Health and Mana:** after the draft, each mage announces their Health rank and their Mana rank (or none). Both are public for the whole game, so both players know each other's max HP, max queue and Feint supply. A mage with neither shows nothing about their pool, but plays with 25 max HP, a queue of 4 and no Death.
6. All other drafted tiles form the mage's **pool**. Pools are hidden.
7. Each mage starts at full HP.

---

## Turns

- Turns are **simultaneous**. Both mages choose in secret, then reveal together.
- Each turn, a mage does exactly one of:
  - **Place** a tile from their pool, or a Feint (if any remain in their supply), into their queue, face-down.
  - **Release**.
- The pool has no order. Any remaining tile may be played. Tiles are **spent** once used, whether they resolve or are canceled.
- **Three to Release:** you can only Release with at least **3 tiles** in your queue. Feints count, so a queue can be all Feints. A queue with fewer than 3 tiles never fires; those tiles sit in limbo.
- **Feints anywhere:** a Feint may go in any slot, including first.
- **Full queue:** the mage must Release on their very next turn.
- **Out of tiles:** a mage who can't make 3 (queue plus tiles plus Feints left is under 3) is **out**. They only pass. Any 1 or 2 tiles already in their queue stay in limbo and never fire (see End of game).

---

## Release

- If either mage Releases, **both** queues flip and resolve. A tile placed on the same turn as the opponent's Release is included.
- A Release with fewer tiles than a spell needs is legal; that spell simply does nothing. Its tiles are still revealed and spent.
- The mage who calls a Release spends at least 3 tiles (real or Feint).
- **Higher Mana:** normally the mage who calls a Release places nothing that turn, while the other mage still places. If the caller's Mana ranks higher, they place one tile (or Feint) too, before the queues flip, if their queue has room. Equal Mana, or neither has any: no extra tile.
- **Round = one Release**, or one "fake" round of ticks once a mage is empty. Ignite, Sunburst, Thunder and Bleed tick once per round; Eclipse lands the round after it's cast.
- **Public information:** the damage each mage has taken (net of healing) and the effects ticking or pending on them, plus each queue's length and each mage's Health and Mana ranks (so max HP, max queue and Feints left). Hidden: pools, the other rankings, and queue contents until Release.

---

## Resolution order

A Release resolves in eight phases. Within a phase everything acts **at once**: a tile that's removed in a phase still does its own job in that phase, and only loses what comes later.

### Phase 1: removals

Every tile below acts at the same moment, even one that's being removed itself. Each one takes the **next** tile of its target kind in the opponent's queue, counted from the front, so several removers of one kind take several targets (a Ward takes the first Thunder, a Cure the next).

- **Atrophy:** each the first Heal.
- **Cure:** the first Sunburst and the first Thunder.
- **Death:** each the first Heal.
- **Eclipse:** each the first Heal.
- **Ignite:** the first Eclipse tile.
- **Jolt:** the first Vampire and the first Bleed.
- **Sunburst:** the first Vampire.
- **Thunder:** the first Jolt.
- **Ward:** the first Bleed, the first Jolt, the first Thunder, and the first 2 Death tiles.

*Example:* your queue is Thunder, Jolt; mine is Jolt, Vampire. Your Thunder removes my Jolt, and my Jolt still removes nothing of yours (you have no Vampire). Your Jolt removes my Vampire. My Jolt, though removed, did its phase-1 job; it just deals no damage later.

### Phase 2: Negates

- **Negate** works on what's left after phase 1. It starts at position 1 of the opponent's queue, or where your previous Negate stopped, and passes over removed tiles, Heal, Cure, Ward, Negate and Eclipse. So the tiles it can take are Atrophy, Bleed, Ignite, Jolt, Sunburst and Thunder, and the Feints, Death and Vampire that block it. It takes the next **two** tiles and removes both.
  - **Feint in the pair:** the Negate does nothing. Feints are the only way to blunt a Negate.
  - **Death or Vampire in the pair:** the Negate removes any tile before it in the pair, is wasted on the Death or Vampire (which stands), and stops there.
  - Both players' Negates act at once and never cancel each other. The next Negate starts after the last tile the previous one reached.

*Example:* your queue is Heal, Feint, Ignite, Death, Sunburst, Thunder; mine has three Negates. The first skips Heal, meets the Feint and does nothing (Ignite is safe). The second reaches Death and is wasted. The third removes Sunburst and Thunder.

### Phase 3: Death and Eclipse

Nothing has changed yet this round.

- **Death:** 5 or more Death tiles left: the opponent dies. Both: tie.
- **Eclipse:** the Eclipse pending on you lands, sized by your HP as it stands now (before any healing or damage this round).

### Phase 4: heal

Count what's left of each spell (n):

- **Cure:** n Cures take n off **every** stack already on you: each Bleed and Sunburst stack, both Ignite slots, and the Thunder stack. Every Cure counts; there's no "leftover".
- **Heal:** restore n, capped at max HP. That's all it does in play.
- **Vampire:** its caster heals ceil(n/2), capped. (Its damage lands in phase 5.)

### Phase 5: damage now

- **Atrophy:** the target's max HP drops by 3n, for good. Damage taken stays the same, so their HP drops by 3n too, and it can never be healed back.
- **Bleed, Ignite, Sunburst:** each hits for n now.
- **Jolt:** 2n damage.
- **Vampire:** n + 3 damage. 
### Phase 6: stacks deal damage

Every stack already on you deals its value: each Sunburst and Bleed stack, both Ignite slots, and the Thunder stack.

### Phase 7: stacks age

- **Bleed:** unchanged.
- **Ignite:** slot 1 is gone; slot 2 moves to slot 1.
- **Sunburst:** each stack loses 1; at 0 it's gone.
- **Thunder stack:** loses 1; at 0 it's gone.

### Phase 8: add new stacks

- **Bleed:** a new stack at n, forever.
- **Eclipse:** becomes pending, landing in phase 3 next round.
- **Ignite:** n goes into slot 2. Two rounds later it's gone, so with its first hit in phase 5 it deals n for 3 rounds.
- **Sunburst:** a new stack at n − 1 (none from a single tile).
- **Thunder:** n + 1 is added to the stack. It first hits next round.

**Stacks, per mage:** one Thunder stack, two Ignite slots (2 and 1), a stack per Sunburst cast and a stack per Bleed cast, and at most one pending Eclipse. Cure wears each stack down separately.

Feints flip and do nothing else. Both queues clear.

## Spells

| Spell | Effect | Answered by |
|---|---|---|
| **Atrophy** | Lowers the target's max HP by 3 per tile, for good (phase 5). Damage taken stays, so their HP drops by the same, and it can never be healed back. Nothing undoes it. Each Atrophy tile also removes one opposing Heal tile (phase 1) | Negate only, in the round it's cast |
| **Bleed** | n damage now and every round after, forever. Each cast is its own stack | Jolt, Negate, Ward; n Cures take n off every stack |
| **Cure** | In phase 1: removes the opponent's first Sunburst and first Thunder. In phase 4: n Cures take n off every stack already on you (each Sunburst and Bleed stack, both Ignite slots, the Thunder stack), for good. Doesn't touch Eclipse | — |
| **Death** | 5 or more Death tiles in one Release: the opponent dies. Both land: tie. Each Death tile also removes one opposing Heal tile (phase 1), even one Ward removes | Ward (2 per Ward), early Release |
| **Eclipse** | Lands next round for a share of the target's current HP, rounded up: ¼ at 2 tiles, ⅓ at 3, ½ at 4, ⅔ at 5, ¾ at 6. **Total eclipse** at 7 or more: all of it, a kill. Uses HP at the start of the landing round. Each Eclipse tile also removes one opposing Heal tile (phase 1), even one Ignite removes, so a single tile still does something | Ignite (cast round only; once it's pending nothing stops it), early Release, staying low |
| **Health** | Sets max HP: 40 / 38 / 36 / 34 / 32 / 30 / 28 from #1 to #7 (25 without). Grants twice its rank's tiles as Heal tiles: 30 / 26 / 22 / 18 / 14 / 10 / 6 | — |
| ↳ **Heal** | Restores n, capped at max HP | Atrophy, Death and Eclipse (each tile cancels one Heal tile) |
| ↳ **Max HP** | How much damage you can take. Only Atrophy lowers it during the game | — |
| **Ignite** | n damage per round for 3 rounds: n now, and n into Ignite slot 2, which moves to slot 1 the next round (3n in all). Each Ignite tile removes one opposing Eclipse tile (phase 1, in the round both are cast) | Negate; Cure wears it down once it's on you |
| **Jolt** | 2n damage, now. Each Jolt tile removes one opposing Vampire tile and one opposing Bleed tile | Negate, Ward, Thunder |
| **Mana** | Sets your queue: 8 / 7 / 7 / 6 / 6 / 5 / 5 from #1 to #7 (4 without). Grants Feint tiles: 30 / 20 / 16 / 12 / 8 / 4 / 0 | — |
| ↳ **Feint** | Does nothing, but protects against Negate: a Feint in a Negate's pair voids it | — |
| ↳ **Queue** | How many spells you can string together into one Release | — |
| **Negate** | In phase 2, from the front (or where your last Negate stopped): skips removed tiles, Heal, Cure, Ward, Negate and Eclipse, then removes the next two. A Feint in the pair voids it; it's wasted on Death or Vampire and stops there. Negates never cancel each other | Feints, Death or Vampire in front |
| **Sunburst** | n now, then a stack at n − 1 that loses 1 a round (fades over n rounds). Each cast is its own stack. Each Sunburst tile removes one opposing Vampire tile | Negate, Cure (removes the first; then n Cures take n off the stack, which also ends it sooner) |
| **Thunder** | Nothing now: adds n + 1 to your Thunder stack on the opponent (one stack per mage). From next round the stack deals its value, then loses 1. Rolling thunder: n + 1, n … 1 from next round, longer when topped up. Each Thunder tile removes one opposing Jolt tile | Negate, Ward, Cure (removes the first; then n Cures take n off the stack) |
| **Vampire** | n + 3 damage and heals you ceil(n/2), capped at max HP | Jolt, Sunburst |
| **Ward** | In phase 1: removes the opponent's first Bleed, Jolt and Thunder, and first 2 Death tiles. Negate can't touch it | — |

Odd counts waste a tile for some spells. That's intended.

### Damage by tile count

Total damage. **@n** = the round by which all of it has landed, counting the round it's cast as 1. Eclipse's fraction is of the target's current HP at the start of the landing round, rounded up. "Death" means 40 or more, lethal against any mage (max HP runs 25–40); for those, **@n** is the round it reaches 40. Bleed hits n now and n every round after, so from 5 tiles it shows the round it reaches 40.

| Tiles | Atrophy (max HP) | Bleed (per round) | Death | Eclipse | Ignite | Jolt | Sunburst | Thunder | Vampire (+heal) |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 3 | 1 | — | — | 3 @3 | 2 | 1 @1 | 3 @3 | 4 (+1) |
| 2 | 6 | 2 | — | ¼ HP @2 | 6 @3 | 4 | 3 @2 | 6 @4 | 5 (+1) |
| 3 | 9 | 3 | — | ⅓ HP @2 | 9 @3 | 6 | 6 @3 | 10 @5 | 6 (+2) |
| 4 | 12 | 4 | — | ½ HP @2 | 12 @3 | 8 | 10 @4 | 15 @6 | 7 (+2) |
| 5 | 15 | Death @8 | Death | ⅔ HP @2 | 15 @3 | 10 | 15 @5 | 21 @7 | 8 (+3) |
| 6 | 18 | Death @7 | Death | ¾ HP @2 | 18 @3 | 12 | 21 @6 | 28 @8 | 9 (+3) |
| 7 | 21 | Death @6 | Death | Death @2 | 21 @3 | 14 | 28 @7 | 36 @9 | 10 (+4) |
| 8 | 24 | Death @5 | Death | Death @2 | 24 @3 | 16 | 36 @8 | Death @8 | 11 (+4) |

- **Atrophy** is the one damage nothing undoes: each tile takes 3 off the target's max HP for good, so Heal and Vampire can't heal it back, and Cure has no stack to wear down. Each tile also cancels an opposing Heal tile, and only Negate stops it, so it's the answer to Heal builds the way Jolt is the answer to Vampire. Five tiles take 15 off for good, more than half of a mage with no Heal.
- **Eclipse** takes a share of the target's current HP (¼, ⅓, ½, ⅔, ¾), so it hits hardest against a healthy opponent (against 40 HP: 10 at 2 tiles, 14 at 3, 20 at 4, 27 at 5, 30 at 6) and barely matters against a wounded one. At 7 tiles it's a **total eclipse**: all of the target's HP, a kill a round after casting. That needs a queue of 7, so Mana at #5 or better. Tiles past 7 are filler. A total eclipse is rarely the plan: it's the jackpot when a player goes for a big Eclipse and the opponent brought no Ignite. Death is the other kill, and the opposite kind: five Death tiles is a hail mary a player commits to on purpose. Death kills at 5 tiles at once and unseen, and Ward stops it; total eclipse kills at 7 a round later in public, and only Ignite stops it. Each Ignite in the cast round removes a tile and steps it down one row (total → ¾ → ⅔); the step from ¾ to total is the biggest, so the 7th tile matters most. Max HP is public, so both players can work out an Eclipse's size exactly. Once an Eclipse gets through, nothing stops it: the pending Eclipse is public, but the target can only brace. So Ignite has to be guessed into the same Release; an Ignite that guesses wrong still deals its damage. Healing in the rounds before it lands makes a partial Eclipse hit harder; against a total eclipse, it doesn't matter.
- **Ignite** is flat: n a round for 3 rounds. 1 tile gives 3, 2 tiles give 6, 4 tiles give 12. It's the best damage per tile at small stacks (it beats Sunburst at 1–4 tiles and ties it at 5) and falls behind Sunburst and Thunder in big ones. Alone it tops out at 33 (11 tiles). Only Negate stops it at the door; Cures then wear the stack down (n for n). Each Ignite tile also cancels an Eclipse tile cast in the same Release, so Ignite is Eclipse's answer the way Thunder is Jolt's.
- **Sunburst** fades: n now (phase 5), then a stack at n − 1 that deals and loses 1 each round. The big tick lands immediately, so the answers are Negate and Cure's phase-1 removal; Cures in later Releases (n for n) then trim every remaining tick, which also ends it sooner. Alone it reaches 40 only at 9 tiles (by round 7) or 10 (by round 5).
- **Thunder** rolls in: nothing the round it's cast, then the stack deals its value and loses 1 each round (n + 1, n … 1 from next round). The + 1 makes up for the round it waits: the totals match the old ramp's, a round later. There's only one stack per mage: each new cast tops it up, so a steady stream of Thunder keeps it rumbling (each cast brings its own + 1). Its Jolt cancel is immediate, so it's worth casting late too. Ward, Negate and Cure's removal stop it at the door; once it's on the stack, n Cures take off n, so only each cast's + 1 gets through an even trade. Alone it reaches 40 at 8 tiles by round 8, 9 or 10 by round 6, 11 by round 5.
- **The built-in cycle:** Thunder beats Jolt, Jolt beats Vampire, Vampire beats defensive pools, and Negate, Ward and Cure beat Thunder. Sunburst also beats Vampire; Ignite beats Eclipse; Negate also beats Jolt and Sunburst, and Ward stops Jolt.

---

## End of game

- A mage at **0 HP or less** loses. Both at 0 or less at the same time: **tie**.
- **A pool runs empty:**
  1. A mage with tiles left but fewer than 3 in reach (queue + pool + Feints) is out; a mage with 3 or more queued may still Release them first.
  2. An out mage only passes. As long as they still have Ignite, Sunburst, Thunder, Bleed or a pending Eclipse on the opponent, the opponent keeps playing (placing and Releasing).
  3. Once nothing of theirs is still on the opponent, the empty mage **loses**. (Having tiles left is a big advantage: the opponent failed to kill you with everything they had.)
  4. **Exception:** if the opponent has also run out of tiles and has nothing on the empty mage, it's a **tie**.
- HP rules throughout, so the empty mage's only way to win is for their remaining effects to finish the opponent.

---

## Design intent

- Matchups should feel like rock-paper-scissors: every build has things it beats and things it loses to.
- Turtle (pure defense) should be bad.
- Negate should be part of most pools, but a mostly-Negate pool should be hard to make work.
- Death is a rare hail mary that stays a threat.
- Eclipse is an opener that softens a healthy opponent, and with Mana a second finisher (total eclipse); Death is the finisher of last resort.
- Each defense has its own job: **Negate** cancels two tiles at a time from the front (after the other removals; skips Heal, Cure, Ward, Negate and Eclipse; voided by Feints; wasted on Death and Vampire); **Ward** stops burst now (Jolt, Thunder, Bleed, 2 Death tiles each); **Cure** blocks incoming Ignite, Sunburst, Thunder and Bleed and wears down every stack for good; **Heal** restores HP and raises max HP. Eclipse's answer is Ignite, a damage spell, like Thunder for Jolt.

---

## Open questions

1. **Pending Eclipse and the end rule:** assumed to count as "something still on the opponent." Low stakes so far: in the simulator nearly every game ends by damage or Death before either pool runs dry (0–6% of wins come while the winner is dry).

## Watch in playtest

- **Death:** down to 50% of pools, ending 20% of games, once the bots stopped it at 3 + 2 × Wards. The first attempt is still unseen. Each Ward removes 2 Death tiles, so with W Wards queued a Death needs 5 + 2W tiles. Negate can now remove a Ward before it acts, so "Negate early, Death late" is a real combo, and a Ward is only certain if no opposing Negate reaches it first.
- **Stopping a Death:** on your Release turn the opponent places one more tile, so your last safe Release is at 3 + 2W tiles (3 with no Ward), (Negate can't touch a Ward). Releasing later lets a full Death fire. A defender facing a shown Death is held to short rounds; Death players can front-load support or Feints.
- **Defense came back:** Cure 69%, Heal 77%, Ward 37%. Negate is the exception (0%).
- **Thunder:** in 34% of pools after its first run, ranked #1 in two of the equilibrium builds (pure Thunder, and Thunder with Ignite and Eclipse). Thunder-led Eclipse builds score 0.70–0.76 against the field. Jolt still 79%, so the cancel hasn't pushed Jolt out.
- **Bleed:** n per round and stacking (was ceil(n/2), and before that non-stacking). In its trial run it rose from 31% to 44% of pools, with two Bleed-led builds scoring 0.68–0.73 against the field. Cures (n off every stack, from v1.1; Cure no longer blocks incoming Bleed, and Heal no longer touches it) are its main brake; watch for Bleed piling up faster than they can clear it, or (now) being cleared too easily.
- **Big Sunbursts fed by Mana:** the hand-built Sunburst burst (never call early, Negate and Ward in front, fill a queue of 9 with Sunburst) scored 0.72–0.75, stronger than anything the search found. The field settled with it at 11% and Negate rose to 22%, so it has answers (Negate, Cure, Vampire+Jolt), but it's the strategy to watch: only Negate and Cure stop Sunburst, and it grows faster than its tile count.
- **The 3-tile stream:** Releasing at 3 every round makes Death impossible and stacks Thunder ramps; switching to Sunburst once Vampire shows covers its weak spot. It beats Death and slow Eclipse builds, loses to Vampire+Jolt, Negate/Ward walls and Cure-heavy pools. A good example of adaptive human play that the bots' search can't build.
- **Negate** is the weakest spell in the simulator (14% of pools), but it stays as is. Its value is in reading the opponent (no-Mana queues have no Feints; learn where their payload sits), which the bots don't do, and a damage-heavy field should make it popular with humans. Watch it in human playtests.
- **Vampire filler:** n + 3 makes a single Vampire tile worth 4 damage + 1 heal, so expect one low-ranked Vampire in many pools (intended). It's in 62% of pools. One Jolt or Sunburst wipes a lone tile; a big stack loses only 1 damage per cancel.
- **Ignite:** at n for 3 rounds (Dec 21) it reached 99% of pools and games fell to 3.7 Releases, so it went to n − 1. That was before Cure answered Eclipse, slot-by-slot cancelling, two-tile Negate, and the current ranks. Under v1.1 it fell to 5% (its Eclipse-opener builds died), so it's back at n for 3 rounds (v1.1).
- **Queue order (v1.1 phases):** only Negate cares about order now. Feints, Death and Vampire in front shield what's behind them, and where a Negate sits decides where it starts. Everything else acts at once. Watch whether Negate, now the clean-up spell (it skips removed tiles and every defence), earns its place, and whether losing the slot-order game makes queue-building too flat.
- **Death or Vampire as a Negate shield:** Negates are wasted on them, so one or two in front protect the rest of a queue. Kept for now.
- **Feint-led queues:** with the first-tile rule gone, a Feint can soak the first Negate, so Negate is weaker and Mana stronger than before.
- **Jolt:** no longer in every pool since HP went to 25 + Heal (79% in the latest run, even with Thunder cancelling it).
- **Eclipse:** now a table, ¼ ⅓ ½ ⅔ ¾ then total at 7 (v1.1; sixths had two runs, the table none). From v1.1 its answer is Ignite (each tile cancels one in the cast round; from Dec 23 nothing stops a pending one), not Cure. In the sixths runs Eclipse fell to 7–18%: it loses value as the target gets wounded and bots don't save it for the opening. The ¼ at 2 tiles should help the opener.
- **Sunburst:** fades from n starting the round it's cast, and cancels Vampire like Jolt. In 47% of pools. Ward no longer blocks it; only Negate and Cure do.
- **Sunburst vs. humans:** a long play whose effects are public once it flips. Real players should answer it better than bots (saving Cure, racing it).
- **Bleed and the end rule:** Bleed counts as "still on the opponent." An opponent with no Heal or Cure left can never outlast an empty mage's Bleed and must kill instead.
- **Heal:** sets max HP (25 without it, up to 40) and heals. In 63% of pools; watch that it doesn't become an automatic pick.
- **New rank counts (15 / 12 / 10 / 8 / 7 / 5):** first run: every spell in 27%+ of pools except Negate.
- **Mana's smaller pool** is the intended cost of the all-in strategy.
- **v1.1 first run:** games got longer (8.9 Releases) and more defensive (Heal and Cure 75% of pools). The top build rose to 29% (v1.0's was 17%): Death+Bleed (B H T M C D), a Bleed and Thunder build with one Death shot and Mana #4. Ignite nearly dropped out (5%) and Eclipse halved (18%); small Eclipses still make up most casts and totality is rare (2% of casts). Mana held up (70%) and #5 is a real pick, but nobody took #6. Negate rose a little (28%). Worth watching: whether the 29% build is a real problem or a one-run spike, and whether Ignite needs help.
- **v1.1 with Ignite n × 3:** Ignite came back (51% of pools) and the top build dropped to 23%, but Heal is now in 97% of pools (19% of tiles), close to mandatory, and Eclipse fell to 7%: the sixths make small Eclipses weak and the field doesn't build the Mana-backed big ones. Negate 10%. Watch Heal (is 25 + Heal tiles too good a stat on top of healing?) and whether Eclipse needs its small end back.
- **v30 (Atrophy at 3, eight phases):** games got much shorter (4.8 Releases) and the field swung: the hand-built Jolt+Eclipse queue rose to 31% and a Vampire+Bleed build with Atrophy third took 30%. Atrophy itself is a support pick (29% of pools, never a main spell). Cure (16%), Sunburst (14%) and Negate (12%) are the low spells now. With games this short, check whether Atrophy at 3 is speeding everything up.
- **v31 (Atrophy at 4, Jolt cancels Bleed):** the spread is back near v1.0 (ten builds, top 18%), but Ignite is in 81% of pools, Eclipse fell to 14% and Thunder to 24%. Watch Ignite.
- **v32 (smarter bots, same rules):** Ignite fell from 81% to 30%, so v31's figure was mostly a bot habit. An Atrophy build took 32% and Eclipse fell to 6%. Watch Atrophy as a main spell, and Eclipse.
- **v34 (tournaments with gatekeepers):** Atrophy is in 63% of pools and in seven of the seventeen builds; Heal (80%) and Vampire (79%) ride along with it. Atrophy at 4 may be too strong.
- **Sim floors (Dec 25):** Cure (bet on the first Sunburst or Thunder, timed trims), Eclipse (baiting Ignite, sizing, timing) and Death (bluffing with Mana declared, reading the opponent's Wards) all reward reading the bots don't do; expect humans to pick them more than the sim does.
- **Health as stamina (Dec 25, bots can't see it):** with twice its rank as Heal tiles, Health is also a deep pool of filler casts: a high-Health mage runs out of tiles later (and the empty mage loses), can pad a queue to 3 or fill the turn the opponent calls without spending damage, and Negate skips Heal. The bots only cast Heal when hurt and never play for the long game, so Health's sim numbers are a floor.
- **v39 (Health declared, double Heal tiles, Death cancels Heal):** Atrophy came down to 66% and Death came back (38% of pools, four Death-led builds at 29%), but Mana is back in every pool (half at #7) and 69% skip Health even with doubled Heal tiles. Vampire is at 80%, Negate 74%.
- **v38 (declared Mana, higher-Mana tile):** Mana stopped being a tax (every rank used, 29% skip it) and Eclipse came back to 37%, but Atrophy reached 91% of pools even at 3, the top build is 28%, and games fell back to 5.4 Releases. Ignite fell to 15%, which may be why Eclipse returned.
- **v36 (seven ranks):** Mana at #7 is close to an auto-pick (66% of pools; 96% have Mana somewhere). It unlocks Death, and Death is in 69% of pools. Eclipse fell to 0% even with its Heal cancel. Games are longer (8.0 Releases), as hoped.
- **Feint use (Dec 25, quick check, seven ranks, 20,000 games):** bots use few Feints: the median is 0 at every Mana rank and the 90th percentile is 7–9. Only low Mana runs out (#6: 26% of games, #5: 8%, #4: 3%). The bots under-use Feints, so this says little about the top of the scale; humans should use more. Games averaged 8.0 Releases (a mixed field, not an equilibrium).
- **v35 (Atrophy at 3, test):** the most even spread yet: every spell but Eclipse between 26% and 67% of pools, top build 11%. The rules still say 4.
- **Jolt and Atrophy at 4 (Dec 24 bot tests, v30 field):** with Jolt cancelling Bleed, Jolt+Ignite scored 0.71 and the Mana Atrophy build 0.65, the two highest. Watch both, and whether Bleed (four answers now: Jolt, Negate, Ward, Cure) drops out.
- **Atrophy (new Dec 23; 4 per tile Dec 24, back to 3 on Dec 25 after v34–v35):** 3 off max HP per tile, permanent, cancels a Heal tile per Atrophy tile, stopped only by Negate in the cast round. Earlier tests, at 3 per tile with Ward also stopping it: Hand-built bots scored 0.05–0.24 against the v29 field at 1 per tile, 0.17–0.28 at 2, and 0.34–0.53 at 3 (the same build shapes with Jolt: 0.29–0.58). Watch whether it's picked, whether it turns games against Heal and Vampire builds, and whether permanent max-HP loss feels fair or feels like a slow Death.
- **Eclipse in human play (Dec 23 bot tests):** Eclipse looks like a good spell the bots can't play. Jolt, then Eclipse until the queue fills, scores 0.49 against the v29 field: it beats patient and Vampire builds every game and loses every game to Death builds. Jolt, Eclipse, Eclipse, Releasing at 3, scores 0.40 with the matchups flipped: it beats the Death builds (they never get five Death tiles down) and loses to the Vampire builds. A player who picks the short or long form for the opponent should beat both. Watch whether players find both plays, and whether Ignite feels like enough of an answer. A total eclipse isn't meant to be planned: it's what happens when a player goes for a big Eclipse and the opponent has no Ignite to stop it.
- **v29 (Ignite stops Eclipse in the cast round only, Eclipse bots added):** Eclipse is a counter-pick: the Jolt+Eclipse queue beats patient and Vampire builds every game and loses every game to Death builds, and averages 0.49 against the field without joining it. A total eclipse is meant to be rarer than Death, so a low Eclipse share may be fine. Vampire (77%) is still the most-taken spell; Heal (64%) and Jolt (63%) recovered. Death builds are 22% of the field and end 19% of games.
- **v28 (Cure at n, Heal only heals, Negate passes over Eclipse):** the field spread back out (ten builds, top 19%) and Jolt came back (35% of pools), but Vampire is now in 81% of pools and is the biggest tile share (19%): with Heal reduced to healing, Vampire's heal is the best healing in the game, and Jolt and Sunburst are its only answers. Heal fell to 40%. Games got shorter (6.2 Releases). Eclipse only reached 7%. Watch Vampire first, then Eclipse.
- **v27, first run of the v1.1 engine:** the field narrowed to seven builds with the hand-built Sunburst burst on top (32%), and two spells nearly dropped out: Jolt (6% of pools; Thunder is in 69% and cancels it) and Eclipse (3%; its answers are many and its fractions fall as HP falls). Bleed is in 94% of pools, mostly as a low rank. Heal eased from 97% to 68%. Negate rose to 44%, its best showing. Watch Jolt and Eclipse first.
- **Single Thunder stack (v1.1, simulated once, v27):** n + 1 into one stack, first hit next round; the totals match the old ramp a round later. Each cast brings its own + 1, so three 1-tile casts put 6 on the stack where one 3-tile cast puts 4: watch whether the 3-tile stream gets too strong. Cure hits Thunder twice (the first tile at the door, then n off the stack), and Ward and Negate stop it too; if Thunder drops out of pools, Cure's phase-1 removal is the first thing to look at.
- **Cure at n, Heal only heals, Negate passes over Eclipse (v1.1, not simulated):** watch whether Cure at n shuts down stacking builds (Bleed was 94% of pools in v27; two Cures now clear every stack of 2 or less), whether Heal (68% in v27) drops out once it no longer answers Bleed, and whether Eclipse (3%) comes back with Ignite as its only answer, or overshoots. On paper, check how many stacks are on the tracker at once.
- **Playing for the kill with max HP hidden:** the bots never react to the opponent's HP (only their own, for Heal), so the simulator says nothing about lethal timing. Humans will hold a Release until a burst looks lethal, or switch to defense when low. With max HP private, that becomes a read on the opponent's Heal rank (25 to 40) rather than a sum. Watch whether bluffing a high max HP matters, whether Eclipse gets too unreliable to plan with, and whether paper games need the end-of-game slip check. **Eclipse as a probe:** the amount an Eclipse lands for is public (a share of the target's start HP, rounded up), so it narrows the target's HP to a band (about 4 values at 2 tiles, 2 at 4 tiles), and with public damage taken, their max HP and Heal rank. A cheap 2-tile Eclipse becomes a scouting tool; only Ignite or Negate (down to 1 tile, which lands for nothing) hides it. Watch whether small Eclipses get drafted for this.

---

## App design (web/phone)

- **Screen 1 – Ranks:** 7 ranked dropdowns (15/13/11/9/7/5/3), no duplicate picks, short labels with full descriptions below. Live totals: max HP, max queue, Feint supply, pool size. Lock ranks → "Waiting for opponent."
- **Screen 2 – Build queue:** queue slots sized by max queue. Seven spell buttons with counts left (Mana never appears; if drafted, Feint takes its slot), plus Release and Pass (Pass greyed while you have tiles). Illegal moves disabled (Release greyed until 3 tiles are queued; full queue = Release only). Your HP (current / max) and the damage the opponent has taken (their max stays hidden), plus both sides' effects (Sunburst and Thunder next tick and rounds left, Ignite per round and rounds left, Bleed per round, Eclipse next round); opponent's queue length shows only filled tiles. Lock-in shows "Waiting for opponent."
- **Screen 3 – Reveal:** both queues side by side by slot; the eight phases play in turn (removals all at once with lines from remover to target; Negate pairs bracketed, Feint voids shown; Death and the landing Eclipse; healing; the hits that land now; stacks deal; stacks age; new stacks added); your HP and the opponent's damage taken, before and after; per-round history. No running tally of the opponent's revealed types.
- **Glyphs:** Jolt lightning bolt, Ignite flames, Sunburst a sun with rays, Thunder a storm cloud with sound rings, Bleed blood drop, Eclipse a sun ring with a dark disc across it, Death white skull on black, Negate red X, Ward shield, Heal flexed arm, Cure open hand, Mana wand, Vampire fangs, Feint white tile with a centre dot.

---

## Simulation log (Dec 21–22)

Bots are simple: they follow a plan per queue and Release early when the opponent's queue gets long. Since Dec 22 they also Release at 3 once the opponent has shown Death, and queue Cure once Ignite or Sunburst has shown. Once Death has shown, they Release by 3 + 2 × their queued Wards (if the opponent's max queue can still fit a Death past those Wards). They don't bluff on purpose. Results stress-test the rules; they aren't a verdict on balance. From the build search onward, "equilibrium" means the mix of builds that nothing can beat on average. Since the latest run they also order their slots: Negates first against a shown Thunder, Ward or Negate; Ward and Cure early against a shown Negate; Thunder early against a shown Jolt; one Death or Vampire in front as a shield against a shown Negate. Wards count toward the safe Release point only if the opponent hasn't shown Negate.

**Current balance (v39, Dec 25: v38's rules plus Health declared (max HP public), Health granting twice its rank as Heal tiles, and Death cancelling a Heal per tile):** sixteen builds, top 16%: Vampire (N V S P J T M) 16%, Vampire+Sunburst 10%, Death+Atrophy 9%, then thirteen at 2–8%; four Death-led builds total 29%. Games average 6.4 Releases (v38: 5.4); Death ends 26%. Mana is in every pool (50% at #7); Health in 31% (69% skip it). Tile shares count Heal tiles at double.

| Spell | In pools | Of tiles | v38 in pools | v38 of tiles |
|---|---|---|---|---|
| Atrophy | 66% | 13% | 91% | 17% |
| Bleed | 36% | 6% | 66% | 9% |
| Cure | 25% | 3% | 59% | 7% |
| Death | 38% | 4% | 24% | 3% |
| Eclipse | 38% | 4% | 37% | 8% |
| Health | 31% | 11% | 41% | 5% |
| Ignite | 44% | 6% | 15% | 2% |
| Jolt | 48% | 5% | 51% | 7% |
| Mana | 100% | 9% | 71% | 9% |
| Negate | 74% | 12% | 60% | 6% |
| Sunburst | 51% | 6% | 33% | 5% |
| Thunder | 41% | 4% | 57% | 7% |
| Vampire | 80% | 12% | 71% | 12% |
| Ward | 28% | 5% | 23% | 4% |

Mana's share of tiles is the spell tiles its rank uses up (it has no tiles of its own in v1.1).

**Lessons that held up:**
- Mixed builds beat single-focus ones. Hidden drafting keeps rock-paper-scissors alive: every champion the search found was answered within a round or two.
- Feints (Mana) are the natural answer to stacked Negates; Ward is the natural answer to Death.
- One-tile "munchkin" Releases were a tactic, not a build, and mostly a tile-economy trick (the caller fires 1 tile against the other side's 2). The 3-tile minimum ended them.
- Ceil formulas make single tiles the most efficient play (seen with Bleed and Vampire). Watch for that whenever a spell rounds up.

| Change | Result |
|---|---|
| First 9-build tournament | The outlast rule decided ~39% of games; Turtle won only by outlasting |
| Jolt 2n, Ignite n × ceil(n/2) | Kills decided half of games; fast damage beat slow Sunburst |
| Death threshold 6 → 5 | Death landed ~64%; a healthy counter relationship with Turtle and Negate control |
| Eclipse added; Bleed ceil(n/2) | Range 0.39–0.63, the tightest at the time |
| Draft 7 of 11, then 6 of 12 at 15/12/10/8/6/4 | Big top rank inflated Heal (30 HP) until max HP became 12 + ceil(Heal/2) |
| Jolt tuned 2n+2 → 2n+1 → 2n−1 → **2n** | 2n fit the design intent best (range 0.36–0.64) |
| Eclipse 4(n−2), Sunburst delayed | Range 0.42–0.57, every build within ±0.08 of even |
| Build search and iterated metagame | Strong builds exist but each has a counter; equilibrium was a 3-way cycle dominated by Bleed (76%) |
| Leftover Cure permanent; Bleed doesn't stack | Bleed fell to about a third of optimal play; equilibrium spread to five builds |
| Ward blocks 1 of each attack (was −1 damage) | Ward went from dead pick to useful; equilibrium spread to eight builds |
| Ward also blocks Death; Death immune to Negate | Death became dominant (lands 78–89%); a Death/Sunburst duopoly |
| Vampire added (n−1), then n+1 with Jolt as its counter; Ward moved to step 2 | Vampire+Ward strong (0.68) but the duopoly held |
| **Ward 2 against Sunburst and Death; Eclipse off Ward's list** | Duopoly broke: Vampire+Jolt led, Death became a supporting threat |
| **Eclipse 10 at 3 / 16 at 4+; Sunburst 0, 1 … n** | Eclipse went from 0% to the top (52%); 3 of 4 new search builds were Eclipse. Negate walls are its counter. Sunburst dropped out |
| **Eclipse (n−1)/(n+1) of current HP; Sunburst 1 + ramp; Ward 1 Sunburst / 2 Death** | Wide 8-build mix before searching; after searching, Death with Feints 42% and Eclipse+Jolt 39%. Eclipse is now a real opener paired with Jolt; Sunburst back as Vampire's partner |
| **Sunburst fades: 0, then n, n − 1 … 1** | Eleven-build equilibrium, none above 17%. Cure (13% → 53% of pools) and Negate (4% → 42%) came back. Sunburst itself fell to 16% of pools; most Sunburst-led builds score ~0.2 |
| **Sunburst fades starting now: n, n − 1 … 1** | Eight builds, none above 22%. Sunburst back to 30% of pools (and ranked #1 in the top build); Cure 64%, Negate 51%. Every spell in 30%+ of pools |
| **Jolt 2n − 1** | Fifteen builds, none above 16%. Jolt still in 100% of pools (24% of tiles). Vampire up (38% → 47% of pools), Bleed up (35% → 53%), Ignite up; Cure (64% → 34%) and Negate (51% → 32%) fell back. |
| **Trial: Vampire @2** (Jolt cancels only in the cast round; not adopted) | Broke the field: five builds, three Vampire-led (top 31%), Vampire builds winning 73–90%. Heal 100% of pools; Cure, Negate, Mana collapsed. Win breakdown: ~99% of wins by damage, ~0% while dry, so it wasn't the end rule but the rhythm (land one, queue the next) with Jolt still guessing blind. Vampire stays instant |
| **Jolt back to 2n; Sunburst cancels Vampire** | Before searching: nine builds, none above 19%. Search found Eclipse J H V E D I (0.88 vs field), which took 37%. Sunburst 29% → 37% of pools; Jolt still 100%. Ward, Cure, Mana, Bleed fell to about a fifth of pools |
| **3-tile minimum to Release** (Feints count; first-tile rule dropped; can't make 3 = out) | Eleven builds; Eclipse (J V H M E B) 33%, Death+Jolt 23%. Death builds about half the equilibrium. Within that mix, Death ended 42% of games vs 27% without the minimum; games shorter (2.7 vs 3.6 Releases). Jolt 96% of pools (first time under 100%); Cure collapsed to 6% |
| **HP 25 + Heal tiles; max queue 5 + ceil(Mana/2)** | Ten builds, none above 15% (four Eclipse, four Death, two Sunburst). Games 6.6 Releases (was 2.7); about 23 of 55 tiles used per mage. Jolt off 100% for the first time (66%); Bleed 76%, Eclipse 71%, Ward 67%. Death still ends 35% of games (bots don't stop it at 3); Cure 18%, Negate 24%. 10% of games now go to both mages running dry |
| **Ward off Ignite/Sunburst; Vampire n + 3; Negate skips Ward/Heal/Cure; bots Release at 3 after seeing Death and queue Cure after seeing Ignite/Sunburst** (on HP 25 + Heal, queue 5 + ceil(Mana/2)) | Games 7.0 Releases. Death in 95% of pools and still ends 33% of games; Ward fell to 8% and Cure to 2%. Vampire 31% → 70%. Eclipse (J H V E D I) 36% of the equilibrium, six builds. Defense collapsed: the first Death attempt is unseen, and the blind answer (Ward) lost its other uses |
| **Ignite n for 3 rounds; Thunder added; bots' Death stop at 3 + 2 × Wards** | Seven builds, top 25%: Eclipse (J H V E D I) 25%, Death+Jolt (S V D I J M) 25%, Eclipse+Thunder (T I H E M S) 21%, Thunder (T J H N C W) 14%, Eclipse+Vampire 12%. Thunder in 34% of pools and ranked #1 in two equilibrium builds. Death 95% → 50% of pools, ending 20% of games (was 33%). Ward 8% → 28%, Cure 2% → 16%. Ignite 83%. Bleed collapsed to 1%, Negate 15%. Games 5.0 Releases (was 7.0) |
| **Bleed stacks again** | Narrowed to four builds, all Eclipse or Death: Eclipse (J H V E D I) 32%, Eclipse+Thunder 31%, Eclipse+Vampire (M I V E B W) 18%, Death+Jolt 18%. Bleed 1% → 18% of pools, but Ignite 99%, Eclipse 82%, and Negate and Cure 0%. Games 3.7 Releases. New search builds scored 0.80–0.84 against the field |
| **Ignite n − 1 for 3 rounds; Eclipse (n − 1)/(n + 2); Cure answers Eclipse (incoming and in the landing round)** | Eleven builds, none above 24%: Death+Ignite (T S H D I C) 24%, Vampire+Sunburst (S V H B J C) 17%, Eclipse+Vampire 14%, then Death+Jolt, Thunder+Vampire and Thunder at 8% each. Cure 0% → 69% of pools; Heal 77%. Every spell in 29%+ of pools except Negate (0%). Games 6.3 Releases (was 3.7); Death ends 31% |
| **Slot-by-slot cancelling; Negate takes two tiles (voided by a Feint or Negate)** | Eleven builds, none above 24%: Death+Ignite (T S H D I C) 24%, Eclipse+Vampire (M I V E B W) 17%, Vampire+Jolt (J H V W M C) 16%, then Death+Jolt, Vampire+Sunburst, Thunder+Vampire and Eclipse+Jolt at 7–9%. Negate 0% → 7% of pools; Ward 37% → 51%, Mana 29% → 49%. Every other spell in 29%+ of pools. Games 7.3 Releases; Death ends 25%. Bots don't plan slot order yet |
| **Trial: Bleed n per round** (with Eclipse back to (n − 1)/(n + 1), Negate able to take Ward, and bots ordering their slots) | Fifteen builds, none above 23%: Death+Ignite (T S H D I C) 22%, Eclipse+Vampire 19%, Vampire+Sunburst 11%, Vampire+Jolt 9%, Death+Jolt 8%, then ten smaller. Bleed 31% → 44% of pools (5% of tiles); the search found two Bleed-led builds at 0.68–0.73 against the field. Eclipse 29% → 42%. Ward 51% → 40%. Negate fell to 3% even with Ward as a target. Games 6.1 Releases; Death ends 24% |
| **Trial: Negate works on Vampire** (only Death wastes it; on top of Bleed n) | Negate 3% → 52% of pools. Vampire 66% → 24%, Mana 47% → 17%, Jolt 53% → 22%. The field turned defensive and slow: Heal 94%, Cure 83%, Bleed 78%; Bleed-led builds hold half the equilibrium (Bleed+Sunburst 32%, Bleed 19%). Games 10.8 Releases (was 6.1); 8% of games end with both mages out |
| **Trial: rank tiles 15 / 12 / 10 / 8 / 7 / 6** (on top of Negate working on Vampire and Bleed n) | More defensive still: Negate 52% → 90% of pools, Bleed 90%, Heal and Cure 74%. Jolt and Vampire dropped to 0%. Death didn't rise (18%). Eight builds, Bleed+Sunburst 31% on top. Games 11.4 Releases; 12% end with both mages out |
| **Rank tiles 15 / 12 / 10 / 8 / 7 / 5; Negate back to wasted on Vampire** (with Bleed n) | Fourteen builds, none above 19%: Death+Jolt (S V D I J M) 19%, Eclipse+Vampire (V S B E I W) 17%, Vampire+Jolt 16%, Death+Ignite 13%, then ten at 7% or less. Every spell in 27%+ of pools except Negate (14%, up from 3%). Vampire back to 69%, Jolt 55%. Games 7.0 Releases; Death ends 21% |
| **Hand-built 3-tile stream added to the field** (pool T S C H M B: Release at 3 every round; Thunder ×3, switching to Sunburst ×3 once Vampire shows; Cure swapped in when effects are on you or an Eclipse is pending) | It scored 0.58 against the previous equilibrium and 0.60 against the whole field, the first strategy to beat the field that the search hadn't found. The field absorbed it: fourteen builds, none above 24%, with the stream at 8%. Eclipse+Vampire (V S B E I W) rose to 24%. Negate 7%. Games 6.9 Releases; Death ends 18% |
| **Hand-built Sunburst burst added to the field** (pool S T N W M B: never call early; Negate, Ward in front (Ward, Ward once Negates run out), then fill the queue with Sunburst, then Thunder, Bleed, Feints) | It scored 0.72 against the previous equilibrium and 0.75 against the whole field. The field absorbed it: seventeen builds, none above 17%, with the burst at 11%; Vampire+Jolt (its worst matchup) rose to the top. Negate 7% → 22% (it's one of only two answers to Sunburst). The Thunder/Sunburst stream dropped out. Games 7.4 Releases; Death ends 18% |
| **v1.1: Eclipse in sixths (total eclipse at 7); Mana by rank (queue 6–11, Feints 5–30)** (search may now aim Eclipse at 7+) | Twelve builds, top 29%: Death+Bleed (B H T M C D, Mana #4) 29%, Sunburst burst 14%, Vampire+Jolt 12%, Vampire+Sunburst 9%, Thunder 9%, Eclipse+Vampire 7%. Heal and Cure 75% of pools, Thunder 37% → 58%; Eclipse 33% → 18%, Ignite 25% → 5%, Vampire 65% → 43%. Mana 70%, mostly at #4–#5 (none at #6). Eclipse casts: 2–3 tiles in two-thirds of them; a total eclipse in 2%, by two builds that put Eclipse at #3 with Mana at #2 or #4. Games 8.9 Releases (was 7.4); Death ends 20% |
| **Ignite n per round for 3 rounds** (on v1.1) | Ten builds, top 23% (was 29%): Death+Bleed 23%, Ignite+Vampire (V S H I J W) 20%, Vampire+Jolt 13%, Ignite+Sunburst 10%, Thunder/Sunburst stream 7%, Death+Ignite 7%. Ignite 5% → 51% of pools (7% of tiles). Heal 75% → 97% (19% of tiles). Eclipse 18% → 7% and Negate 28% → 10%. The search's new builds were all Vampire with Thunder or Ignite (0.78–0.83 against the field). Games 8.2 Releases; Death ends 20% |
| **v1.1 engine: seven phases, stacks (n − 1 wear-down), Ignite slots, one Thunder stack (n + 1, Cure takes n), Ignite against Eclipse, Eclipse quarters** | Seven builds, top 32%: Sunburst burst 32%, Vampire+Ignite (H S V T B C) 30%, Death+Sunburst (H V P W D B) 17%, Thunder (W H C T N B) 7%, Vampire+Jolt 6%, Bleed+Sunburst 5%, Eclipse+Vampire 3%. No search challenger joined. Bleed 54% → 94% of pools, Thunder 41% → 69%; Jolt 46% → 6%, Eclipse 7% → 3%, Death 35% → 17%. Heal 97% → 68%. Games 8.6 Releases; Death ends 10%. |
| **Cure takes n off every stack; Heal only heals; Negate passes over Eclipse** (v28) | Ten builds, top 19%: Ignite+Vampire (V S M B D C) 19%, Sunburst burst 19%, Vampire+Thunder (V J P T C W) 15%, Bleed+Vampire (V S M B H D) 15%, Death (J S H V D M) 11%, then five at 6% or less. Vampire 56% → 81% of pools (19% of tiles), Mana 38% → 79%, Death 17% → 54%, Jolt 6% → 35%; Bleed 94% → 62%, Heal 68% → 40%, Thunder 69% → 44%, Negate 44% → 22%; Eclipse 3% → 7%. Games 8.6 → 6.2 Releases; Death ends 14%. |
| **Ignite stops Eclipse in the cast round only (nothing stops a pending one); two hand-built Eclipse bots added (Jolt or Cure in front, then Eclipse until the queue fills)** (v29) | Ten builds, top 24%: Vampire+Ignite (V S J D H C) 24%, Death (J S H V D M) 16%, Vampire+Thunder (V J P T C W) 16%, Sunburst burst 13%, Bleed+Vampire 10%, then five at 6% or less. Jolt+Eclipse queue held 2.5% before the search, then dropped out; it scores 0.49 against the final mix (beats Sunburst burst and the Vampire+Jolt/Thunder builds every game, loses every game to the three Death builds); Cure+Eclipse queue 0.39. Heal 40% → 64%, Jolt 35% → 63%, Cure 39% → 54%; Mana 79% → 60%, Bleed 62% → 37%; Vampire 81% → 77%; Eclipse 7% → 4%. Games 6.5 Releases; Death ends 19%. |
| **Atrophy added at 3 max HP per tile; healing before damage (eight phases); Vampire's heal before damage** (v30) | Nine builds, top 31%: Jolt+Eclipse queue (hand-built) 31%, Vampire+Bleed (B V A H T W) 30%, Death+Bleed 12%, then six at 6% or less. Atrophy is in 29% of pools (5% of tiles), always as a support rank, never a build's main spell. Eclipse 4% → 42%, Bleed 37% → 66%, Thunder 41% → 57%; Jolt 63% → 34%, Death 57% → 26%, Cure 54% → 16%, Sunburst 37% → 14%, Negate 16% → 12%. Games 6.5 → 4.8 Releases; Death ends 15%. |
| **Atrophy at 4 per tile, cancels Heal, Negate only; Jolt cancels Bleed** (v31) | Ten builds, top 18%: Death (V P J D M S) 18%, Ignite+Vampire 15%, Jolt+Eclipse queue 14%, then seven at 4–9%, two of them Atrophy-led (18% together). Ignite 43% → 81%, Sunburst 14% → 55%, Negate 12% → 34%, Cure 16% → 28%; Bleed 66% → 40%, Eclipse 42% → 14%, Thunder 57% → 24%, Heal 73% → 53%, Vampire 78% → 63%. Games 4.8 → 5.2 Releases; Death ends 16%. |
| **Smarter bots, no rule change** (v32): Cure sized to stacks, bracing for Eclipse, holding Ignite and Ward on what's shown, answering Vampire and Jolt, Feints against Negate, all in when the opponent is low (short Eclipse queues and early Releases tested worse and were left out) | Eleven builds, top 32%: Atrophy (A P M J W V) 32%, Poison+Bleed 12%, Thunder+Jolt 11%, then eight at 2–9%. Ignite 81% → 30%, Eclipse 14% → 6%; Jolt 36% → 51%, Atrophy 39% → 49%, Sunburst 55% → 69%, Cure 28% → 39%, Thunder 24% → 35%. Games 5.2 → 5.7 Releases; Death ends 11%. In head-to-head tests the smarter bots beat the old ones only slightly overall (Bleed builds most). |
| **Random tournaments, v32 rules and bots** (v33): three brackets of 512 random builds, pods of 8 play round robins, top 2 advance, each survivor adds a mutant per round; the 48 survivors, the hand-built builds and v32's winners play everyone-against-everyone | Survivors scored 43% against v32's winners; only three made the mix (14%). Pods of random builds reward beating weak builds. |
| **Bigger tournaments with gatekeepers** (v34): ten brackets of 2,048, 40 games a pair; from round 3 every pod holds one of v32's winners, which takes a place if it finishes top 2 | 128 survivors scored 53% against v32's winners; 17 builds in the mix, 11 of them new, top 16% (a new Vampire+Atrophy). Atrophy is in 63% of pools (13% of tiles), Heal 80%, Vampire 79%, Negate 49%; Bleed 23%, Sunburst 26%, Eclipse 10%. |
| **Atrophy at 3 per tile (test), tournaments as v34, v34's winners as gatekeepers** (v35) | 100 survivors scored 46% against v34's winners; 17 builds in the mix, 8 new, top 11% (Bleed+Vampire). Atrophy 63% → 46% of pools (13% → 11% of tiles), Heal 80% → 67%, Vampire 79% → 47%; Bleed 23% → 49%, Cure 24% → 47%, Death 34% → 48%, Ignite 41% → 52%, Thunder 28% → 42%. Eclipse 6%, Sunburst 26%. Every spell but Eclipse sits between 26% and 67%. |
| **Seven ranks 15 / 13 / 11 / 9 / 7 / 5 / 3; Mana queue 8–5 (4 without), Feints 30 / 20 / 16 / 12 / 8 / 4 / 0; Death needs Mana; Eclipse cancels a Heal per tile; Atrophy at 3; bots queue a Feint per Negate seen and guess the opponent's queue** (v36; tournaments as v35, v35's winners converted to seven ranks as gatekeepers) | Fourteen builds, top 14%: Death (C H A D V S) 14%, Bleed+Atrophy 11%, Sunburst burst 8%. Tournament winners scored 42% against v35's. Mana 96% of pools (66% at #7), Bleed 75%, Death 69%, Atrophy 66%, Negate 65%; Eclipse 0%, Thunder 28%, Sunburst 31%. Games 8.0 Releases; Death ends 13%. |
| **Mana declared after the draft; a caller whose Mana ranks higher places one more tile; bots use the opponent's public max queue** (v38; v36's winners as gatekeepers; the v37 Eclipse-slide test was stopped) | Eleven builds, top 28% (Vampire+Atrophy, E V B A J N T, no Mana). Tournament winners scored 58% against v36's. Atrophy 66% → 91%, Eclipse 0% → 37%, Thunder 28% → 57%, Cure 43% → 59%; Death 69% → 24%, Ignite 42% → 15%, Mana 96% → 71% (spread across all ranks). Games 8.0 → 5.4 Releases; Death ends 20%. |
| **Health declared (max HP public); Health grants twice its rank as Heal tiles; Death cancels a Heal per tile** (v39; v38's winners as gatekeepers) | Sixteen builds, top 16% (Vampire, N V S P J T M). Tournament winners scored 51% against v38's. Atrophy 91% → 66%, Death 24% → 38%, Vampire 71% → 80%, Negate 60% → 74%, Mana 71% → 100% (50% at #7); Bleed 66% → 36%, Cure 59% → 25%, Health 41% → 31%. Games 5.4 → 6.4 Releases; Death ends 26%. |

---

## Settled / removed

- Stall prevention: Feinting only costs tempo, and mutual Feinting becomes a game of chicken. A Release needs 3 tiles; all-Feint Releases are allowed but use up the finite Feint supply.
- Response tile: removed. Each turn is simply place or Release.
- Health: removed. Max HP comes from Heal.
- Air, Shadow, Light: removed (from the old element concept).
- Meta effects (peeking, stealing, reordering): ruled out. Spells act on mages; Negate, Ward and Cure act on incoming tiles.
- Per-spell two-tile minimum: rejected as awkward; each spell's formula sets its own small-count behavior. (The 3-tile minimum is on Releases, not spells.)
- Eclipse stays delayed (lands next round). Landing immediately would let it combine with same-round damage (at the old 20 HP, 4 Eclipse + 3 Jolt killed a full mage in one Release) and would remove the warning round.
- Release needs 3 queued tiles (Feints count). It ends one-tile munchkins, and 3 is the highest minimum that still lets you stop a Death. Replaced the first tile rule and the no-empty-Release rule.
- Max HP 25 + #Heal and max queue 5 + ceil(#Mana / 2) (were 12 + ceil(#Heal/2) and 6 + ceil(#Mana/2)): games went from under 3 Releases to about 7, and each mage now uses about 23 of 55 tiles. (Mana's queue is by rank from v1.1.)
- Vampire n + 3: the munchkin isn't an issue under the 3-tile minimum, and a strong single tile puts Vampire in many pools as low-ranked filler.
- Negate skips Heal and Cure (they always resolve) but can take a Ward, and is still wasted on Death and Vampire, so those two keep their reason to be drafted. Ward was taken off the skip list so Negate can answer Ward, the main answer to Death.
- Thunder added as a 13th type: a slow ramp (1 … n + 1, longer so there's time to cancel it) that cancels Jolt on cast. It makes a four-way cycle (Thunder > Jolt > Vampire > defense > Thunder) and gives Ward and Cure something to block.
- Bleed stacks again: the no-stack rule was dropped after Bleed fell to 1% of pools.
- Cure answered Eclipse (incoming tiles, and leftovers off a landing Eclipse) until v1.1, which gave that job to Ignite.
- Resolution is two passes: cancelling slot by slot (slot order decides who acts first; targets are searched from the front), then each spell's surviving tiles are added up. Spell formulas depend on tile counts, so effects can't resolve one tile at a time.
- Negate cancels two tiles from the front; a Feint or Negate in the pair voids it (Negate against Negate cancels both).
- Eclipse as a table: ¼, ⅓, ½, ⅔, ¾ at 2–6 tiles and a total eclipse (a kill) at 7 (v1.1, not yet simulated). Sixths, (n − 1)/6, came first and had two runs; they read oddly to a person and made 2 tiles too weak (⅙), so the table uses quarters and thirds that anyone can work out. Before that it was (n − 1)/(n + 1), whose fractions (5/7, 7/9 …) nobody can work out at the table. The table matches the old value at 5 tiles and puts a public, counterable kill at 7 beside Death's hidden one at 5. Earlier, (n − 1)/(n + 2) plus Cure over-nerfed it (82% → 29% of pools).
- Ignite n per round for 3 rounds (v1.1): was n − 1, which left 1 tile doing nothing and Ignite at 5% of pools once small Eclipses weakened. The flat +3 a cast helps the small stacks Ignite is actually ranked for, and a 1-tile Ignite is now a real filler.
- Mana by rank, with no tiles (v1.1, one simulator run): queue 5 + 1 per rank step (6 to 11) and 5 Feints per step (5 to 30). Was 5 + ceil(#Mana / 2) and 3 Feints per Mana tile (queues 8–13, 15–45 Feints). Mana is never cast, so counting its "tiles" was artificial; the rank table has no ties, trims the biggest queues, and 30 Feints per player matches two printed Feint sheets.
- Death cancels one Heal per tile (Dec 25, v39 with doubled Heal): life against death. A partial or Warded Death still strips Heals, so a low-ranked Death has a use again. Heal now has three answers (Atrophy, Death, Eclipse); few pools hold all three, and with Heal doubled there are more Heal tiles to cancel.
- Health and Mana (Dec 25): Health sets max HP and grants twice its rank's tiles as Heal tiles (was one Heal tile per rank tile; not yet simulated); Mana sets the queue and grants Feint tiles. The spell table lists Heal and Max HP under Health, and Feint and Queue under Mana.
- Declared Heal (Dec 25, not yet simulated): Health's rank is announced with Mana's, mainly for Eclipse, whose size depends on the target's HP. Drafting neither keeps all seven ranks hidden, at the cost of 25 max HP, a queue of 4 and no Death.
- Declared Mana and the higher-Mana tile (Dec 25, v38): the caller of a Release used to lose a placement; a caller whose Mana ranks higher now places too. Mana rank is announced after the draft (simpler than comparing in secret), which makes max queue, Feint supply and whether Death is possible public. Lore: mages sense stronger Mana. In a quick random-field check, the higher-Mana mage's score went from 49% to 61%. Mana at #7 costs a 3-tile spell, which is weak anyway.
- Eclipse cancels one Heal per tile (Dec 25, not yet simulated): a single Eclipse used to do nothing; now every tile is worth something, even one Ignite removes (removals act at once). Atrophy and Eclipse are the two answers to Heal.
- Seven ranks, 15 / 13 / 11 / 9 / 7 / 5 / 3 (Dec 25, not yet simulated; first written as 15 / 12 / 10 / 8 / 7 / 5 / 3, then made odd numbers stepping by 2, which is easier to remember and adds a tile at #2–#4): half of the 14 spells, and the 3-tile rank is a tech slot, a small answer or surprise rather than a plan. Mana's scale: queue 8, 7, 7, 6, 6, 5, 5 from #1 to #7 and 4 without Mana; Feints 30 at #1, a jump to 20 at #2, then 16, 12, 8, 4, and none at #7 (Mana-first is the Feint pick; #5, queue 6 and 8 Feints, is a sweet spot). A queue of 11 was never going to be used, the lower ceiling should lengthen games, and climbing Mana mostly buys Feints (bluff). Mana at #7 is a pure key: a fifth slot, so Death, and nothing else. A total eclipse (7 tiles) now needs Mana at #3 or better. A queue of 4 can't hold 5 Death, so Death needs Mana; a Death pool without Mana is a mistake the rules don't guard against. Speed pools that Release at 3 or 4 never need Mana. Converting six-rank builds: Death without Mana gets Mana at #7; others pick their #7 (Mana or any spell).
- Tiles per rank 15 / 12 / 10 / 8 / 7 / 5 (was 15 / 12 / 10 / 8 / 6 / 4): low ranks are worth more, and the bottom two ranks are clearly different (7 against 5), so the last pick is a real choice. The near-tie is between #4 and #5 instead. 15 / 12 / 10 / 8 / 6 / 5 and 15 / 12 / 10 / 8 / 7 / 6 were considered; 7 / 6 was trialled alongside Negate cancelling Vampire, so it wasn't a clean read.
- Bleed does n per round (was ceil(n/2)): it had fallen to a shallow secondary pick, and every defense but Negate also answers it.
- Max HP was private from Dec 23 to Dec 25 (now public: Heal rank is declared with Mana, so Eclipse and lethal sums are exact; a mage who drafts neither shows nothing about their pool). Original note: Max HP is private; damage taken is public (Dec 23). Public max HP gave away the Heal rank on turn 1. Now Heal rank shows only through play, Eclipse and lethal sums become reads, and Heal gains a little hidden buffer. The simulator's bots still read HP directly.
- Mana's extra tile is intended: a bigger queue means the opponent fills first and must call, so the Mana player places one more tile that round. It's part of what the Mana rank buys.
- Negate stays as written despite low simulator numbers: the bots can't read opponents, and with this many damage builds it should earn its place in human play.
- Cure at n, Heal only heals (v1.1, Dec 23, after v27): n Cures take n off every stack (was n − 1, and n off Thunder only). Heal restores n and sets max HP but no longer wears down Bleed, so Cure is the one answer to stacks and each spell has one job. Cure tiles now trade one for one against stack damage; Thunder's + 1 is the only stack damage that gets past an even trade.
- Negate passes over Eclipse (v1.1, Dec 23, after v27, with Eclipse at 3% of pools): its answer is Ignite alone. Eclipse doesn't stop a Negate the way Death and Vampire do, so it can't shield what's behind it.
- Stacks (v1.1, first run v27): each cast of Ignite, Sunburst or Bleed is its own stack, Thunder is one stack per mage. Was: answers wore stacks down at n − 1 for n (Cures every stack, Heal every Bleed stack), to keep any single answer from being too strong; v27 ran that, and Bleed reached 94% of pools. Was before that: a leftover Cure took 1 a round off each type, not each stack.
- Eight-phase resolution (v1.1; first written as five phases, then seven), replacing the two-pass slot-by-slot reveal: 1 removals all at once; 2 Negates on what's left; 3 Death and the landing Eclipse, before anything else changes; 4 healing (Heal, Vampire's heal, Cure's wear-down); 5 the damage that lands now; 6 stacks deal; 7 stacks age; 8 new stacks are added. Healing got its own phase before damage (Dec 23) so nobody has to ask which comes first; it means a Vampire's heal can be wasted if its caster is at full HP. Each phase is one sweep with one verb. The old wording follows: 4 Heal, Cure, Jolt, Vampire; 5 stacks added and ticking. Everything in a phase acts at once, so there are no order chains: a Jolt removed by Thunder still removes a Vampire. Negates skip removed tiles, Heal, Cure, Ward and Negate, never cancel each other, and are voided only by Feints. Cure removes the first Sunburst and Thunder, and n Cures wear every existing stack down by n − 1 (no more leftovers); it no longer blocks Ignite or Bleed. Pass 1 was the hardest part of the game to resolve on paper; the cost is the slot-order tactics, which now live only in where Negates and their shields sit.
- Jolt cancels Bleed (Dec 24, simulated in v31): each Jolt tile removes the first Vampire and the first Bleed. With Atrophy at 4 per tile, Jolt was about to drop out (the Jolt-led build scored 0.18 against the v30 field); cancelling Bleed brought Jolt builds back to 0.42–0.71 without touching the Atrophy builds.
- Atrophy (Dec 23–25): a 14th spell, one tile = 3 off the target's max HP for good (4 on Dec 24; 3 again from Dec 25, when 4 put Atrophy in 63% of pools), and each tile removes an opposing Heal tile; only Negate stops it. Was 3 per tile and also stopped by Ward (v30); 1 and 2 per tile tested too weak, and bot tests showed Ward and the Heal cancel barely moved it, so it went to 4 with the Heal cancel as its identity. First drafted as Mark, a stack that killed when it passed max HP; a stack can't pass 25+ with 15 tiles, and "Mark > current HP" turned out to be the same as lowering max HP, so it became that. No stack, so Cure doesn't touch it; Negate stops it at the door.
- Single Thunder stack (v1.1, not yet simulated): one Thunder stack per mage. A cast adds n + 1 (n alone was Sunburst a round late, strictly worse); Cure takes n off it, so each Cure tile answers a Thunder tile and only the cast's + 1 gets through an even trade; from the next round the stack deals its value and loses 1 (rolling thunder, n … 1). Replaced the ramp (1 now, up to n + 1, a stack per cast), which needed each stack's current value and its max tracked separately. Thunder no longer hits in the round it's cast; that delay is what sets it apart from Sunburst.
- Ignite in two slots (v1.1): it hits n now, and n goes into slot 2, which moves to slot 1 next round and comes off after that. A mage has at most two Ignite slots on them, so it's a fixed track.
- Ignite answers Eclipse (v1.1, not yet simulated): each Ignite tile cancels an Eclipse tile in phase 1, in the round both are cast; once an Eclipse is pending, nothing stops it (Dec 23, after v28: n Ignites used to take n − 1 off a pending Eclipse, the last n − 1 rule; hand-built tests showed that was what held Eclipse down). Cure no longer touches Eclipse. Per-stack Cure made Cure much stronger, so it gave up Eclipse; Eclipse (7% of pools in the last run) gets a little stronger; and every damage spell but Bleed now has a counter among the others (Thunder for Jolt, Jolt and Sunburst for Vampire, Ignite for Eclipse).
- Tile names (unique initials): Jolt (was Blast), Ignite (was Scorch, originally Burn), Negate (was Counter), Feint (was Bluff), Release (was Cast), Ward (was Shield), Sunburst (was Glow, originally Poison), Thunder (new), Eclipse (was Extended). Initials: J I S T B E D V N W H C M F R.
- Name: **Glyf** (working title Runewar conflicts with Fantasy Flight's *Runewars*).
- Unused damage shapes, if a spell is ever swapped: Decay, Exponential, Drain, Retaliate, Self-cost, Regen.

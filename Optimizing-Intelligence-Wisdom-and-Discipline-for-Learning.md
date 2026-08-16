# Optimizing Intelligence, Wisdom & Discipline for Learning

> 🎯 **Scope: this page is about learning skills, and *nothing else*.** It looks at Intelligence, Wisdom, and Discipline **only** through the lens of how fast you turn field experience into skill ranks. These same three stats also drive spell damage, contested spells, spirit health, concentration, and many guild abilities — **none of that is considered here.** If you're building for combat, PvP, or a specific guild ability, weigh your training differently and treat this page as just the learning half of the picture.

This is a deep-dive companion to [[Statistic Training|https://github.com/elanthia-online/dr-scripts/wiki/Statistic-Training]]. That page tells you *what* order to train stats in; this page explains *why*, with the actual formulas and the math behind "get your mentals to 100" — purely for **skill learning**. If you just want the short version, read the TL;DR and stop.

The three "mental" stats — **Intelligence**, **Wisdom**, and **Discipline** — are the only stats that affect how fast you learn skills, and how fast you learn is all this page cares about. Every formula and number here comes from [Elanthipedia's Experience article](https://elanthipedia.play.net/Experience); sources are linked throughout and collected at the bottom.

> ⚠️ **These numbers are player-reverse-engineered** from the [`CONVERT`](https://elanthipedia.play.net/Convert_command) command and GM posts. They match every hard number a GM has ever published (see the [Intelligence check](#does-this-actually-match-the-game) below), but treat them as "extremely good approximations," not gospel.

---

## TL;DR

*(Ranked purely by learning speed. Discipline in particular is more valuable than this list suggests once you count its non-learning uses.)*

1. **Train Intelligence, Wisdom, and Discipline to 100.** This is the community meta and it's correct. Below 100, points are cheap; at 100 the TDP cost per point jumps 5×.
2. **After 100, feed only Intelligence and Wisdom, and keep them roughly balanced** (Wisdom a touch ahead — [see why](#keep-intelligence-and-wisdom-balanced)). Leave Discipline at 100.
3. **Discipline is the weakest learning stat** — roughly a third the strength of the other two, point for point. It's still worth 100 (cheap points, and it helps everything *else* in the game), but it's the first stat you stop feeding.
4. **The only "effect" breakpoints are 30 and 60.** Above 60 the benefit is a perfectly straight line — 120 and 150 are not magic numbers, they're just round budgeting targets.

---

## What each stat does

| Stat | What it controls | Source |
|---|---|---|
| **[Intelligence](https://elanthipedia.play.net/Intelligence_(stat))** | The **size** of each skill's experience pool (how much field exp you can bank before you [mind lock](https://elanthipedia.play.net/Experience#Mindstates)). | [Experience § Stats and learning](https://elanthipedia.play.net/Experience#Stats_and_learning) |
| **[Wisdom](https://elanthipedia.play.net/Wisdom_(stat))** | The **pulse size** — the fraction of your pool that converts to real ranks on each pulse. Bigger pulses = faster ranks. | [Experience § Stats and learning](https://elanthipedia.play.net/Experience#Stats_and_learning) |
| **[Discipline](https://elanthipedia.play.net/Discipline_(stat))** | **Both** pool size and pulse size, but weakly ("a little bit of everything"). | [Experience § Stats and learning](https://elanthipedia.play.net/Experience#Stats_and_learning) |

Only your **base** stats count toward learning — spell/ability buffs to Int/Wis/Disc do **not** increase your pools or pulses. (Confirmed on the [Intelligence](https://elanthipedia.play.net/Intelligence_(stat)) and [Wisdom](https://elanthipedia.play.net/Wisdom_(stat)) stat pages: "uses only base Intelligence" / "uses only base Wisdom.")

### How they combine

Think of it as a pipeline:

```
field exp earned  →  [ POOL ]  →  pulse  →  real ranks
                     (Int, Disc)  (Wis, Disc)
```

Your rate of gaining ranks depends on **both** the size of the pool and the size of each pulse. Intelligence makes the bucket bigger; Wisdom empties it into ranks faster. Because they act on different stages, their effects **multiply** — which is why you want both, not just one.

---

## The formulas

All of this is on the [Experience page](https://elanthipedia.play.net/Experience#Experience_Pool_Size). Skip to [Breakpoints](#the-only-breakpoints-that-matter) if you don't care about the algebra.

### 1. Base pool size

The starting size of a skill's pool, before stats, where **X = your ranks** in that skill ([source](https://elanthipedia.play.net/Experience#Base_pool_size)):

| Skillset placement | Formula |
|---|---|
| Primary | `pool = 15000 × X / (X + 900) + 1000` |
| Secondary | `pool = 12750 × X / (X + 900) + 850` |
| Tertiary | `pool = 10500 × X / (X + 900) + 700` |

### 2. Intelligence bonus

Where **x = Intelligence** ([source](https://elanthipedia.play.net/Experience#Intelligence_Score)):

| Int value | Bonus `i` |
|---|---|
| under 30 | `i = (x − 10) × 60 / 10` |
| 30–60 | `i = ((x − 30) × 30 + 1200) / 10` |
| over 60 | `i = ((x − 60) × 15 + 2100) / 10` |

### 3. Discipline bonus

Where **x = Discipline** ([source](https://elanthipedia.play.net/Experience#Discipline_Score)):

| Disc value | Bonus `d` |
|---|---|
| under 30 | `d = (x − 10) × 20 / 10` |
| 30–60 | `d = ((x − 30) × 10 + 400) / 10` |
| over 60 | `d = ((x − 60) × 5 + 700) / 10` |

Notice the Discipline slopes are exactly **one third** of the Intelligence slopes at every band. That's the "Discipline is weaker" effect made concrete.

### 4. Total pool

Combine them, where **i** and **d** are from steps 2 and 3 and **base** is from step 1 ([source](https://elanthipedia.play.net/Experience#Total_Base_pool)):

```
pool = (1000 + i + d) / 1000 × base
```

So Intelligence and Discipline are just a **percentage multiplier** on top of your base pool.

### 5. Pulse size (Wisdom)

There's no published algebraic formula for the pulse, but GM [Armifer](https://elanthipedia.play.net/Armifer) gave hard numbers on 12/10/2015 ([Experience § Stats and learning](https://elanthipedia.play.net/Experience#Stats_and_learning)). Using value 10 as the 100% baseline, **Intelligence and Wisdom have the identical magnitude**:

| Int **or** Wis value | Multiplier |
|---|---|
| 10 | 100% |
| 30 | 112% |
| 60 | 121% |
| 90 | 125% |
| 120 | 130% |

Wisdom applies this multiplier to your **pulse**; Intelligence applies it to your **pool**. Discipline adds to both at "10% efficacy" per Armifer.

### Does this actually match the game?

Yes. Plug the Intelligence formula (step 2) into the pool multiplier `(1000 + i) / 1000`:

| Int | Formula result | Armifer's number |
|---|---|---|
| 30 | 112.0% | 112% ✔ |
| 60 | 121.0% | 121% ✔ |
| 90 | 125.5% | 125% ✔ |
| 120 | 130.0% | 130% ✔ |

The reverse-engineered formula reproduces the GM's published figures exactly. That's why we trust it.

---

## The only breakpoints that matter

### Effect breakpoints: **30 and 60**

The per-point benefit **halves at 30, and halves again at 60** — for all three stats. Positions are identical; Discipline is just 1/3 the size.

| Stat value | Intelligence / Wisdom, per point | Discipline, per point |
|---|---|---|
| below 30 | **0.60%** | 0.20% |
| 30 – 60 | **0.30%** | 0.10% |
| above 60 | **0.15%** | 0.05% |

### There is **no** effect breakpoint above 60

Above 60 it's a straight line forever. The 61st point of Intelligence and the 300th point are each worth the same 0.15%. So:

- **120 and 150 are not mechanical breakpoints.** They're round-number goals people set, nothing more.
- **149 vs 150 is one point** = 0.15%. Effectively identical.
- If you genuinely don't care about TDP cost, there is no "optimal" stopping point — higher is always linearly better.

### The cost cliff: **100**

Nothing happens to the *benefit* at 100 — the line runs straight through it. But the **TDP cost** to raise a stat jumps 5× ([Attributes § TDP cost formulas](https://elanthipedia.play.net/Attributes#TDP_cost_formulas_for_attributes)). For a character with no racial modifier, the cost of the next point is:

```
cost of next point = value × 3      (below 100)
cost of next point = value × 15     (100 and above)
```

| Going from → to | TDP cost of that point |
|---|---|
| 59 → 60 | 177 |
| 99 → 100 | 297 |
| **100 → 101** | **1,500** |

This cost cliff — not any change in benefit — is the entire reason the community meta is "train mentals to 100." (Racial modifiers shift these costs; check [Attributes § Racial Bonuses](https://elanthipedia.play.net/Attributes#Racial_Bonuses). Or just use `TDP PROJECT <stat> <goal>` in game, which is what the [`train`](https://github.com/elanthia-online/dr-scripts/wiki/List-of-All-Scripts) script does.)

---

## Diminishing returns, in one table

Cumulative learning multiplier from each stat, relative to a value of 10:

| Stat value | Intelligence / Wisdom | Discipline |
|---|---|---|
| 10 | 1.000× | 1.000× |
| 30 | 1.120× | 1.040× |
| 60 | 1.210× | 1.070× |
| 90 | 1.255× | 1.085× |
| 100 | 1.270× | 1.090× |
| 120 | 1.300× | 1.100× |
| 150 | 1.345× | 1.115× |

The first 20 points (10→30) of Intelligence buy you +12%. The next **fifty** points (100→150) buy you +7.5% — and cost 5× as much per point. That's diminishing returns in a nutshell.

---

## Recommendations (for learning)

These recommendations optimize **skill learning only**. See the [scope note](#optimizing-intelligence-wisdom--discipline-for-learning) at the top — combat and guild considerations can and should override them.

### 1. Everyone: all three mentals to 100

Cheap points, big cumulative payoff, and 100 is exactly where the cost cliff hits. There is no reason to stop your mentals between 60 and 100. (Getting all eight stats to 100 costs roughly 40k ranks' worth of TDPs — see [[Statistic Training|https://github.com/elanthia-online/dr-scripts/wiki/Statistic-Training]].)

### 2. After 100, feed Intelligence and Wisdom only

Every point past 100 costs 5× what it used to, so spend it where it does the most: the two full-strength learning stats. Leave Discipline at 100.

### Keep Intelligence and Wisdom balanced

Because pool × pulse **multiply**, the best return comes from keeping the two factors even rather than maxing one. Push them up together.

One subtlety: with Discipline sitting at 100, it has already padded the **pool** (Intelligence) side of the equation. To keep the two multiplied factors balanced, let **Wisdom run a few points ahead of Intelligence** (roughly 5–10). It's a minor optimization — don't sweat it if your stats are already close.

### 3. Discipline is the weakest — but still worth 100

Point for point, Discipline gives about 1/3 the learning of Intelligence or Wisdom (see the formula slopes above; GM Armifer characterizes it as "10% efficacy" — [more on that discrepancy below](#a-note-on-disciplines-strength)). Either way it's your **lowest learning priority**. But its sub-100 points are cheap, and Discipline quietly helps [nearly everything else](https://elanthipedia.play.net/Discipline_(stat)) — fatigue, spell accuracy, contests, spirit health — so 100 is a fine home for it. Just don't pour post-100 points into it for learning's sake.

---

## Worked example: is it worth respec'ing Discipline down?

Say you're a Human at **150 / 150 / 150** (Int / Wis / Disc) and you wonder whether to drop Discipline back to 100 and move those TDPs into Int/Wis.

- Dropping Discipline 150 → 100 refunds **93,375 TDP**.
- Reinvested optimally, that takes you to about **Int 166 / Wis 173**.
- Net change in learning throughput: **+2.3%**.

The pieces:

| Step | Change |
|---|---|
| Losing Discipline 150 → 100 | −1.9% |
| Reinvesting the refund into Int/Wis | +4.2% |
| **Net** | **+2.3%** |

So yes — for **learning only**, it's a small win, because you're trading weak Discipline points for full-strength Int/Wis points. **But** you'd be giving up 50 points of Discipline's combat and utility value. Whether +2.3% learning is worth that is a personal call.

**How far can you go?** If you keep dropping Discipline and reinvesting, the net stays positive down to about **Discipline 45** (the break-even). Below that you lose more learning than you gain back, *and* you're gutting a stat that does everything. The sweet spot is exactly **100** — it's both the peak of the reinvestment curve and the natural cost cliff.

---

## Important caveats

- **Base stats only.** Buffs to Int/Wis/Disc don't help learning. Train the real number.
- <a name="a-note-on-disciplines-strength"></a>**Discipline's exact strength is fuzzy.** The reverse-engineered pool formula makes Discipline 1/3 as strong as Intelligence, but GM Armifer described it as "10% efficacy." Nobody has nailed down Discipline against hard numbers the way Intelligence was verified. Either way, the conclusion is the same: it's the weakest learning stat, take it to 100 and stop.
- **These stats do far more than learning.** Intelligence, Wisdom, and Discipline all feed spell damage, contested spells, spirit health, concentration, and guild abilities — see each stat's page. This guide optimizes *learning only*; if you value combat or a specific guild ability, weight your training differently.
- **The pool × pulse "throughput" model is this guide's synthesis.** The individual formulas are sourced; combining them into a single multiplier to compare builds is our analysis, not an official number. It's a sound approximation, not a promise of exact in-game results.

---

## Sources

- [Experience](https://elanthipedia.play.net/Experience) — the master article for everything above.
  - [§ Stats and learning](https://elanthipedia.play.net/Experience#Stats_and_learning) — GM Armifer's hard numbers.
  - [§ Experience Pool Size](https://elanthipedia.play.net/Experience#Experience_Pool_Size) — the pool formulas.
  - [§ Mindstates](https://elanthipedia.play.net/Experience#Mindstates) — clear → mind lock scale.
- [Attributes](https://elanthipedia.play.net/Attributes) — TDP cost formulas, racial modifiers, the cost cliff at 100.
- [Time Development Points](https://elanthipedia.play.net/Time_Development_Points) — how TDPs are earned.
- Stat pages: [Intelligence](https://elanthipedia.play.net/Intelligence_(stat)), [Wisdom](https://elanthipedia.play.net/Wisdom_(stat)), [Discipline](https://elanthipedia.play.net/Discipline_(stat)).
- [Demystifying the Experience System](http://www.elanthia.org/Learning/) — Isharon's classic explainer.

---

*See also: [[Statistic Training|https://github.com/elanthia-online/dr-scripts/wiki/Statistic-Training]] for a practical stat-by-stat training order.*

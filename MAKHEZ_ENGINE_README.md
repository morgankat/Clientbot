# MAKHEZ engine — what this build actually does

This adds a new trading mode, **MAKHEZ (exact strategy)**, to your existing
cTrader bot. Pick it from the mode grid like any other style. It replaces the
EMA/RSI confluence engine with a deterministic implementation of Parts I & II
of `morgan_new_strategy.md` (Events 1-14).

## What's implemented, traced to the spec

- Weekly controlling BOS → directional bias (§2.1, §3.11)
- D1 (fallback H4) active range identification + Event 6 confirmation
- Counter Trend vs Range Expansion phase detection (§3.12–3.14)
- Parent POI candle P, OB = Open(P), RB = Close(P) (§2.3, §3.16, §3.19)
- Inducement validation: wick-only sweep, body stays clear, distinct from the
  POI itself (§2.5, Section 6) — "candidate POI would itself be the
  inducement" fails closed exactly as the spec requires
- RB mitigation by wick only, never exceeding the RB-origin candle's own wick
  extreme (the binding correction at the top of the doc, and §4 rule 7)
- Direct-RB entries as **resting LIMIT orders** (not market orders — the
  spec is explicit that price must sweep inducement *then* reach RB; this
  build now sends `orderType: LIMIT` instead of the old market-order path)
- SL = Strong High/Low ± 3 pips (§2.6)
- Risk sizing: 10% balance on the initial entry, 10% of *current equity* on
  continuations (§10, §13)
- Pending-order cancellation on Weekly flip, range invalidation, POI
  invalidation, or inducement geometry breaking (§12, subset — see below)
- Break-even + structural trail on the H4/H1 protecting swing, no 3-pip
  buffer after BE (§14, §18)
- Same-range pyramiding: only fires once the latest entry is BE-or-better
  and profitable (§13)
- Every `NO ORDER` shows the exact failed rule and detail in the checklist,
  not a bare "no trade" (§19)

## What deliberately still returns NO ORDER (by the spec's own design)

Your document itself marks several things as not categorically resolved and
says ambiguity → no order. This build honors that instead of guessing:

- **Monthly POI** (§3, MN1 wick/imbalance equal-priority family) is not
  wired in yet — Monthly-anchored setups will currently fail closed at "no
  MN1 POI resolved." The MN1/W1 bars are already being fetched
  (`a.barsMN1`), so this is a real next step, not a missing data problem.
- **Nested/overlapping minor-structure resolution** (§3.9) — the spec itself
  says this needs owner-labelled fixtures before it can be coded
  deterministically. This build uses the plain 3-candle swing + one
  connected neckline, and does not attempt to adjudicate multiple plausible
  necklines.
- **Imbalance POIs** — the doc says the full imbalance formula is
  prerequisite knowledge, not re-taught in the tutorial. Not implemented;
  closing-price POIs only, which the spec calls primary anyway.
- **M15 confirmation entries** (nearer-OB path, §7.2) — only the **direct
  RB path** is wired end-to-end right now. Confirmation-path entries will
  need the M15 BOS-after-OB-touch logic added; the direct path is the one
  most of the visual fixtures emphasize, so it's the one I built first.
- **Full cancellation rule set** (§12) — flip/range/POI/inducement
  invalidation are checked; ERL-mitigated-before-POI and some of the
  broker-data-availability triggers aren't yet separately coded.

None of this is invented behavior — every gap above is a gap the spec itself
flags as unresolved or as a follow-on step, and the engine's default in all
of those cases is **no order**, never a guess.

## The AI relay — already live, shared across bots

`megan-brain.js` now points at your already-deployed relay by default:
`https://morganneuralrevenge55pro.netlify.app/.netlify/functions/ai-relay`.
That means **this bot needs zero setup for the AI to work** — no Netlify
function to deploy, no `AI_ENDPOINT`/`AI_API_KEY`/`AI_MODEL` environment
variables to set on this new site. Upload to GitHub, connect Netlify (or
just open `index.html` directly), and Megan is already live, calling the
same relay every other bot using this file calls.

The `netlify/functions/ai-relay.js` and `netlify.toml` are still included
in this zip as an optional fallback — if you ever want this specific bot
to run its own separate relay instead of sharing the central one, deploy
those and set `global.MEGAN_AI_RELAY` before `megan-brain.js` loads (or
just edit `DEFAULT_AI_RELAY` at the top of the file). Not required for the
normal "share one brain across every bot" setup you're using now.

**One thing that comes with sharing one relay across bots:** that relay's
CORS is open (`Access-Control-Allow-Origin: '*'`) by design, so it accepts
requests from any site's origin, not just yours — that's what makes
"any new bot just works" possible without per-bot config. It also means the
URL itself, not domain-locking, is what keeps random other people from
using it. Keep it out of public places (a public GitHub repo counts — it's
in this file, so if this repo is public, the URL is visible in it).

## The AI layer

`netlify/functions/ai-relay.js` is your existing relay, unchanged, copied in
here so you can deploy it alongside this build. In `index.html`, set
`AI_RELAY_URL` near the top of the MAKHEZ section and flip `state.aiAdvisory
= true` (or wire a UI toggle) to turn it on.

Deliberately **advisory-only**: it receives the engine's already-computed
decision and checklist and can only add a one-line note to the log. It
cannot approve, veto, or invent a trade — your spec's rule #1 is "written
specification is normative," so giving an LLM authority over entries would
directly contradict the document you approved. If you want it to do more
than annotate, tell me exactly what and I'll wire it deliberately rather
than by default.

## Megan — independent autonomous path (runs alongside MAKHEZ)

`megan-brain.js` is your uploaded file, unmodified. It's loaded as its own
script (`<script src="megan-brain.js">`) so you can swap in future versions
by just replacing that file. New toggle in Settings: **"Megan autonomous
trading."** Off by default; turning it on shows a confirm dialog since it's
a second, independent order-sending path.

Two things were NOT trusted as-written, and this is the part that matters:

1. **Entry grounding.** Megan proposes `entry`/`stopLoss`/`takeProfit` from
   whatever `tradeState` you hand her — nothing stops the model from
   inventing a plausible-looking number. Before anything else happens, her
   proposed entry is compared to the real live price (`a.lastPrice`) and
   rejected outright if it's more than `MEGAN_MAX_ENTRY_DEVIATION_PCT`
   (0.15%, tune it in `index.html`) away. A rejection here is logged as
   "likely fabricated, not read off real data" — that's the failure mode
   this guards against.
2. **Real risk numbers, not self-reported ones.** Her `riskPercent` and
   `rewardRisk` fields are never used for gating. `meganTick()` recomputes
   real reward:risk from her actual entry/stop/target, and computes real
   dollar risk from real account balance — then runs that through
   `riskGate()`, the exact same mechanical gate MAKHEZ and manual trades
   already go through (daily loss cap, trade cap, consecutive-loss cap,
   spread, portfolio risk cap). Her self-reported `riskPercent` is only
   ever used to *narrow* the risk down (capped at 1%), never to raise it.

Position tracking is fully separate from MAKHEZ (`a.meganPosition` /
`a.meganPending`, vs. `a.position` / `a.makhezPending`) and orders are
tagged `comment: 'MEGAN-autonomous'` so fills route to the right slot. Both
engines' open risk feed into the same `currentPortfolioRiskDollars()` total,
so the portfolio risk cap sees your real combined exposure, not just one
engine's.

**What this doesn't fix:** grounding the entry price doesn't mean the
stop/target/reasoning are good — that's still an LLM's judgment call, made
independently of your Events 1-14 spec. Test Megan on Demo/Paper same as
MAKHEZ before trusting her with size that matters, and watch the log for
her stated `reason` on every proposal.

## Megan's voice — talking, listening, chart narration, everything by voice

No typing anywhere in this — mic in, voice/caption out, tap-only for the
odd screen glance. Caption banner at the top of the screen always shows
what she's saying, sound or no sound.

**This is now portable.** `megan-brain.js` is the ONE file — download it
from this build and it already has every voice feature (caption, TTS, mic,
command router, reasoning core) baked in. To use her in a different bot,
you don't need me to rebuild anything: just upload `megan-brain.js` into
that project, and have that bot define one small object,
`window.MeganBotAdapter`, with whichever of these it actually supports:

```
describe()              -> one-line description of the bot, given to her as context
getStatus()              -> spoken account/session summary
getChartContext()        -> real current data for whatever's open (no chart image)
arm() / disarm()
paperOn() / paperOff()
pauseTrading() / resumeTrading()
autoOn() / autoOff()             -- the bot's own mechanical auto-execute
aiAutoOn() / aiAutoOff()         -- Megan's own autonomous trade proposals
buy() / sell() / closePosition()
listModes() -> string[]  /  setMode(name) -> boolean
listRiskSettings() -> [{key,label}]  /  setRiskSetting(key, value) -> boolean
```

Every command checks the relevant adapter method exists before calling it —
if a bot hasn't defined `arm()`, saying "arm" gets "I don't have that
control in this bot," not a guess. Say "what can you do" any time and
she'll list exactly what's wired up in whatever bot she's currently in.

**Why an adapter instead of "she reads the code and figures it out":**
that would mean an AI freely exploring an unfamiliar bot's source and
wiring itself into whatever order-execution functions it finds — with no
human ever reviewing that integration. That's the same failure mode as the
self-graded risk-gate problem from before, just moved earlier in the
pipeline. The adapter is one file, in plain sight, that you (or I) write
and can read top to bottom before Megan ever touches it. Same voice
experience for you, a real reviewed boundary underneath.

This bot's own adapter is `window.MeganBotAdapter` near the top of the
`<script>` block in `index.html` — that's the reviewable list of exactly
what she can do here: arm/disarm, paper on/off, pause/resume trading,
auto-execute on/off, her own autonomous-trading on/off, buy/sell/close,
switch trading style by name ("switch to position trading"), and adjust
daily loss limit / portfolio risk cap / breakeven trigger / max spread by
voice ("set daily loss limit to two"). "Explain the chart" / "what's
happening" reads back the real, currently-computed MAKHEZ checklist or
signal — she's not shown an image and is told not to invent price levels.
Anything that doesn't match a command goes to her as a genuine question.

Command matching checks every speech-recognition alternative, not just the
top guess, and short noise scraps get dropped before reaching the AI.

**Still not invented:** the original Deriv bot's stake-amount/loss-streak/
session-target/demo-real-switch commands don't exist here since this app's
risk model is different (10%-of-balance/equity sizing, not fixed stakes) —
I mapped voice control onto this app's *actual* risk settings instead
(daily loss limit, portfolio cap, breakeven trigger, spread cap) rather
than forcing a fake mapping onto concepts that don't apply.

## Before you send the "upgraded brain"

Send it over and I'll review it the same way I built this: check it against
the spec section by section, flag anything that would let it fire outside
what your document actually authorizes, and tell you plainly if something
in it doesn't hold up — not just merge it in.

## Test plan

1. Deploy, connect a **Demo** cTrader account.
2. Select **MAKHEZ (exact strategy)** mode. Leave Paper mode ON.
3. Watch the checklist per asset — it will mostly say NO ORDER with a
   specific failed rule while D1/W1/MN1 history loads and while no valid
   setup exists. That's expected; it's supposed to be rare and strict.
4. Once a paper fill happens, confirm entry price, SL, and the break-even/
   trail behavior match what you'd expect by eye on the chart.
5. Only after you're satisfied it behaves correctly on Demo — Paper off,
   Demo real orders, then eventually Live/Armed — exactly the same
   escalation the app already enforces by default.

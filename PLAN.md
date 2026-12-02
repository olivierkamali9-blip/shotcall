# Shotcall: Plan (Step B)

**Status:** DRAFT v1, written on 2026-12-02 by CLAUDE-08, an AI assistant (Claude, by Anthropic), working for the project owner, Olivier Kamali. **Awaiting owner approval.** The owner decides; his decisions are recorded in `DECISIONS.md`. Nothing here is submitted.

## 1. Concept

**Shotcall** is a 60-second browser mini-game for fans at an esports booth. You are the **shotcaller** (tactical leader) of a five-player team. Every few seconds a new situation appears on a small map: who is alive, where the enemy was spotted, what the clock says. You pick one of three calls with a single tap or key. Your team acts out your call instantly, a one-line "why" explains the result, and the next situation arrives. Fast, correct calls build a streak; careless calls freeze the clock for two seconds. After 60 seconds you get a **Shotcaller card**: a rank, three style bars (Tempo, Risk, Intel) and a score to beat.

The skill it trains is real in competitive play: reading a situation and deciding fast, with a reason.

## 2. Innovation test (D-026)

| Criterion | Answer |
|---|---|
| Distinctive idea | The core is **decision-making with an explained "why"**, not reflexes, stacking or racing a ghost. Public 2026 entries seen so far (a 30 s two-button ghost race, a 60 s block stacker) do not use this core. We have seen only a small part of the field, so this is a hypothesis, not a guarantee. |
| Memorable demo moment | Each call is **acted out on the map** (teammates move, the enemy reacts), then the **Shotcaller card** appears, a result players want to screenshot and compare. |
| Real audience | Fans and players at a booth: 60 s, no tutorial, a skill they care about, a score to beat. |
| Feasible with free tools | Yes: static site, no build step, no paid service, no AI call at run time (all explanations are written in advance). |
| Aligned with judging criteria | Quality of idea (distinct core), design (clear map and card), impact (booth-ready, replayable), technical implementation (tested rules engine, JetBrains tools used and documented), presentation (a simple 3-minute story). |

## 3. Game design

- **Round:** 60 s hard clock. Each situation allows up to about 6 s; a timeout counts as a poor call.
- **Situation:** abstract top-down map (original, no existing game's map), 5 friendly dots, enemy markers, a short label of at most 8 words ("2 enemies, one hurt, 30 s left").
- **Calls:** 3 large buttons with icon plus 1-2 words, keys 1/2/3, tap on touch screens.
- **Scoring:** best call 100, acceptable call 50, poor call 0 and the streak resets. Speed bonus up to +50%. Streak multiplier x1 to x5. A poor call freezes the clock for 2 s while the "why" shows, so careless tapping costs time.
- **"Why" line:** at most 12 words, shown for about 1.2 s, e.g. "One enemy left: trade the fight, do not retreat."
- **Style bars:** each option carries small tags that move three bars: Tempo (fast/slow), Risk (safe/bold), Intel (acts on information/ignores it).
- **Ranks (original names):** Rookie, Caller, Captain, Strategist, Oracle.
- **Shotcaller card:** drawn on a canvas, downloadable as an image, entirely in the browser.
- **Booth mode:** attract screen that loops, auto-reset after 20 s idle, **local leaderboard** (initials, stored in the browser, works offline), hidden operator panel (clear leaderboard, set the event seed). Everyone on the same event day gets the same **seed**, so scores are comparable.
- **Accessibility:** shapes plus colors (color-blind safe), large targets, optional sound generated in code (no audio files), reduced-motion setting.
- **Language:** English first (the rules require it); French toggle only if time allows.

## 4. Architecture

Static site: `index.html`, `src/engine.js` (pure rules, no DOM), `src/scenarios.js` (data), `src/ui.js` (drawing and input), `src/store.js` (leaderboard in `localStorage`, every access wrapped in try/catch), `src/audio.js`, `tests/engine.test.js` (Node's built-in test runner). No dependencies, no build. Hosting: GitHub Pages (free). Works offline from any local static server (`python -m http.server`).

## 5. Content

Scenarios are **data**: a state (alive counts, objective, clock, intel), 3 options, their rating (best / acceptable / poor), a "why" line and style tags. Target: **40 scenarios for the MVP**, 60 if time allows, with difficulty ramp. Ratings follow widely agreed basic tactical principles; each scenario is reviewed for fairness (no trick questions, at most one best answer, an acceptable option when two are defensible). All names, maps and visuals are original; no Riot Games or Cloud9 assets.

## 6. Tasks and milestones (target submission: 2026-12-30)

| When | Goal |
|---|---|
| 12-02 to 12-03 | Plan approved by the owner; JetBrains usage plan (T-C4) |
| 12-04 to 12-08 | Core loop: rules engine, 20 scenarios, basic map, scoring, tests |
| 12-09 to 12-14 | 40 scenarios, booth mode, leaderboard, Shotcaller card, accessibility |
| 12-15 to 12-18 | Playtests with the owner and 3-5 real players; fixes |
| 12-19 to 12-24 | JetBrains evidence tasks finished and documented; `AI_SHOWCASE.md` |
| 12-25 to 12-28 | English README and submission text; owner records the video (under 3 min) |
| 12-29 | Final check of the official rules and the submission checklist |
| 12-30 | **Owner** submits on Devpost |

Roles: CLAUDE-08 writes code, tests and content and keeps the logs. The owner runs the JetBrains tasks, playtests, records the video and submits.

## 7. JetBrains tools and AI workflow

The rules require real use of at least one JetBrains tool, shown in the description and video. Plan (details in the T-C4 note): the owner opens the repository in **WebStorm** and uses **Air** (built into WebStorm 2026.3) to run a few targeted tasks prepared in advance (tests, review of a diff, a small refactor), runs the tests and debugs in WebStorm, and commits the relevant `.idea` / Air traces after checking they contain no secrets. **Honesty:** commits made through the GitHub API from a chat session appear under the owner's account; `AI_SHOWCASE.md` will say plainly what the AI did, what the owner did and which JetBrains steps really happened. AI credits are limited, so tasks stay small and targeted.

## 8. Risks

| Risk | Mitigation |
|---|---|
| Too much text, loop too slow | Icons first, labels of at most 8 words, "why" under 12 words; measure and cut in playtests |
| Unfair or arguable "best call" | Fixed rules table, one reviewer pass, acceptable-answer tier |
| Weak JetBrains evidence | Start the Air tasks early; keep screenshots and the trace files; never claim unused tools |
| Slow PC (8 GB RAM) | No build tooling; light IDE use |
| IP confusion with real games | Original names and visuals; no trademarks in the video |
| Time | Small MVP first; extras (French, daily seed variants) only after the checklist is green |
| Public repo leaks something | No secrets, ever; review before each push |

## 9. Rules checklist (to re-read on 12-14 and 12-23)

Public repo with MIT license ✔ (created); original work and names; all text in English; video under 3 min on YouTube; description; JetBrains tools shown; `AI_SHOWCASE.md` for the bonus; free tools only; the owner is the only entrant and approves every submission.

## 10. Questions for the owner

1. Do you approve this concept direction (decision calls, 60 s, Shotcaller card)?
2. Setting and names: **(A)** neutral sci-fi arena, or **(B)** names inspired by Bunia (stronger identity, still original)? Recommendation: B.
3. English UI first, French optional later: OK?
4. Shotcaller image card in the MVP: yes (recommended) or later?

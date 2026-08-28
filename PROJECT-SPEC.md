# Workout Coach — Project Spec & Decision Log

> **Purpose of this file:** the single source of truth for what this app is, every
> decision we've finalised, the version history, the constraints that never change, what's
> in progress, and what's parked. Read this first in any new session instead of
> reconstructing context from chat. Keep it updated when decisions change.
>
> **Last updated:** 2026-08-28 (v8 LIVE — anatomy complete; v9 calisthenics 2D/3D demos
> implemented on `v9-calisthenics`, not yet deployed — see §6b)

---

## 1. What the app is
A self-contained, mobile-first web app that presents the owner's **6-day muscle-group
split** (Chest / Back / Shoulders / Arms / Legs / Core / Rest) with animated exercise
demonstrations, a goal-adaptive plan, a guided silent-timer workout mode, and per-day
nutrition guidance. It runs entirely in the browser — no server, no build, no accounts.
Shared as a link; testers reached via WhatsApp.

## 2. Live deployment & repo
- **Live URL:** https://thenovalayer.github.io/workout-coach/
  - (Changed 2026-07-08 from `subramaniansivaraj.github.io/workout-coach` — the GitHub
    account was renamed `SubramanianSivaraj` → `thenovalayer`; old URLs redirect.)
- **Repo:** `thenovalayer/workout-coach` (GitHub Pages serves `main`).
- **Local clone:** `Documents/Claude/Potfolio Dashboard/workout-coach-repo` (this repo).
- **Deploy = push/merge to `main`.** GitHub Pages auto-publishes `main`. Nothing else deploys.
- **Toolchain:** `gh` CLI authed; GitHub Desktop installed; VS Code + Live Server is the
  local-preview path (see §7).
- **Branches:** `main` (=live), plus per-version work branches (`v5-3d`, `v5-1`, `v6`,
  `v7-anatomy`). Feature work happens on a branch; we merge to `main` only when a version
  is complete and approved.

## 3. Hard constraints (locked — do not violate)
1. **No audio, ever.** The user plays music from another app; any web audio (beeps, speech
   synthesis) ducks/pauses it, especially on iOS. All feedback is visual/haptic only.
2. **No cloud, no accounts, no tracking.** All state lives on-device in `localStorage`.
   Nothing is uploaded.
3. **Works offline**, static hosting only, no server/build step.
4. **Not a single file anymore** (was v1–v4). Since v5 it's a small static set —
   `index.html` + `three.module.min.js` + `assets/` — still fully static & Pages-hostable.
5. **GO screen requires a tap** to start the next set — no auto-advance (user decision).
6. **Exercise FORM must be correct** in every demo and every illustration. Coaching app —
   bad form is not shippable. All AI art is QA'd against the in-app form cues.
7. **6-day split, 28 exercises, fixed day accent colors** (see §6 table).
8. **Not medical advice** — nutrition guidance carries a disclaimer; no calorie/TDEE math.

## 4. Version history
| Ver | Status | What it added |
|-----|--------|---------------|
| v1 | shipped | Demo-only. Day tabs, exercise cards, animated **SVG stick-figure** demos (procedural pose-interpolation engine). Single self-contained HTML. |
| v2 | shipped | Guided **workout mode**, silent **visual rest timer** (ring, amber ≤15 s), full-screen **tap-to-continue GO** screen, screen wake lock, Android vibration, front/back **muscle-highlight maps**. |
| v3 | shipped | First-run **setup** (goal + session length), **plan adaptation** (reps/rest/RPE by goal; 30 min trims to 3 core lifts; 60 min +1 set on first two), **intensity prescriptions**, optional **per-device weight memory** with overload nudges. |
| v4 | shipped | **Capsule-body** SVG demos: tapered limbs/torso, bar-path guides, ghost start pose, phase labels, working-muscle glow. |
| v5 | shipped | Real **3D mannequin** (three.js r170) for all 28 exercises as a progressive enhancement. 2D/3D toggle, jointed rig reusing the 2D pose data, equipment meshes, muscle glow, 3D traces, phase labels, workout-mode support, battery-aware loop. SVG stays default + fallback. |
| v5.1 | shipped | Realism polish: **tempo-true reps** (slow eccentric by goal), level-held equipment, mannequin breathing, ACES tone mapping + rim light + procedural tile floor. |
| v6 | shipped | **Fuel** nutrition card per training day: weight + veg/non-veg in settings, goal-tuned pre/post-workout guidance, bodyweight-scaled protein/carb grams, avoid list, big-muscle-day note (Tue/Fri), not-medical-advice disclaimer. No calorie math. |
| v7 | shipped 2026-08-11 | **AI anatomy illustrations** — new "Anatomy" demo view: character-locked AI art, two camera-matched poses crossfaded, muscle glow in the day's accent color. Shipped with Chest + Back done. |
| v7.1 | shipped 2026-08-11 | Shoulders day art added (13 of 28). |
| v7.2 | shipped 2026-08-12 | Arms, Core and 3 of 5 Legs added (26 of 28). Single-pose support for Plank Hold / Farmer's Walk. |
| v7.3 | shipped 2026-08-12 | Revised art for bulgarian-split-squat, romanian-deadlift, lateral-raises, decline-bench-press. |
| **v8** | **LIVE** | **Anatomy art complete — all 28 exercises.** squats, lunges and deadlift regenerated with real depth/hinge and back glow; black shorts added throughout. Every exercise defaults to the Anatomy view; 3D and SVG remain available via the stage toggle. |

## 5. Architecture & storage notes
- **Two demo engines** share one pose dataset: SVG (`animate`/`drawFrame`) and 3D
  (`show3D` + `buildRig`, pose mapped via `pose3`). v7 adds a third: AI image crossfade.
- **localStorage keys:** `wc-profile` = `{goal:'m'|'s'|'e', time:30|45|60, food:'v'|'nv',
  wt:<kg|null>}` · `wc-weights` = "1" · `wc-w-<exercise>` = kg · `wc-3d` (legacy) ·
  `wc-view` = 'anatomy'|'3d'|'2d' (current demo mode).
- **Files in repo:** `index.html` (the whole app), `three.module.min.js` (vendored r170),
  `assets/<slug>-a.jpeg`/`-b.jpeg` (v7 art), `PROJECT-SPEC.md` (this), `V5-3D-PLAN.md`,
  `AI-ART-PROMPT-KIT.md`, `README.md`.

## 6. Current initiative — AI anatomy illustrations (v7)
**Goal:** replace the demos with MuscleWiki-style rendered anatomical figures. User
generates the art with **Google Pro** tools (Flow / Imagen / Whisk); Claude writes prompts
and does integration.

**Decisions finalised:**
- **Style:** semi-realistic 3D anatomical adult male, lean muscular, black shorts, no shirt,
  **dark charcoal background `#12151e`** (blends into the app stage — no keying), gym floor,
  soft studio + rim light, 3/4 front-side view, square 1:1, ≥1024px.
- **Two poses per exercise** — `-a` (start/stretched) and `-b` (end/contracted) — that the
  app **crossfades** for pseudo-motion. Isometric/carry (plank, farmer's walk) = single `-a`.
- **Camera match:** generate Pose A, then use it as the reference image for Pose B.
- **Muscle glow uses the DAY'S ACCENT COLOR**, not red:

  | Day | Focus | Color | Hex | Color-forcing note |
  |-----|-------|-------|-----|--------------------|
  | Mon | Chest | coral pink-red | `#ff5c7a` | warm — name it, NO anti-warm negative |
  | Tue | Back | azure blue | `#4d9fff` | add "no red or orange" |
  | Wed | Shoulders | amber gold | `#ffb648` | warm — name it, NO anti-orange negative |
  | Thu | Arms | violet purple | `#a78bfa` | add "no red or orange" |
  | Fri | Legs | emerald green | `#34d399` | add "no red or orange" |
  | Sat | Core | cyan | `#22d3ee` | add "no red or orange" |

  Image models bias "highlighted muscle" to RED, so for the cool colors force it: describe
  as *glowing neon light* (not "highlighted muscle"), front-load the color, and negative-
  prompt `red glow, orange glow, red highlight, warm-colored muscles`.
- **Character consistency — SOLVED via avatar.** A Google Flow character was created from
  the approved **Deadlift lockout** and is used for every generation; the deadlift pair was
  regenerated to match. Identity is now locked at the model level — prompts only carry
  style/background, pose and day-color. Working well across 13 exercises.
- **Integration:** `ANATOMY` map in `index.html` (exercise name → `{a,b}` paths). Exercises
  with art default to the **Anatomy** view; the stage toggle cycles **ANATOMY → 3D → 2D**
  (`wc-view`). Exercises without art are unchanged. Pilot has Deadlift only.
- **Rollout rule (revised 2026-08-11):** ship **day by day** as art is generated — the
  earlier "hold everything until all 28" rule is superseded. Exercises without art fall back
  to 3D/SVG cleanly (verified: even when `wc-view` is stored as `anatomy`, an art-less
  exercise correctly resolves to `2d`). Per batch: verify a/b order → wire into
  `ANATOMY_ART` → verify in local preview → merge to `main`.
- **Decided:** AI stills **replace** the demos (mannequin → fallback), confirmed after pilot.

**Character consistency SOLVED:** a Google Flow **character/avatar** is now created from the
approved deadlift lockout and used for every generation, so the same person appears in all
art. Full character prompt + the short per-exercise prompt format are in `AI-ART-PROMPT-KIT.md`.

## ✅ COMPLETE — all 28 exercises have anatomy art (v8, 2026-08-12)
54 images live (26 pairs + 2 singles). Every exercise defaults to the Anatomy view.
The 3D mannequin and SVG engines are retained and reachable via the stage toggle.

**Lessons worth keeping for any future art work:**
- The model **under-executes end poses** — A and B come back near-identical unless you
  force contrast with geometric anchors ("body forms a capital T", "hip crease below the
  kneecap", "rear knee hovers 10 cm above the floor").
- **Avoid naming the exercise** in the pose sentence for squat/lunge/deadlift — the words
  carry a stock-photo prior of someone standing upright. Describe the body shape instead.
- **Generate the hard end pose FIRST, standalone**, then generate the start pose using it
  as reference. A standing reference image drags the end pose upright.
- **Front-load clothing** ("A muscular man wearing plain black athletic shorts, …") —
  clothing described late in a long prompt gets dropped and the figure comes back nude.
- **Glow must be contained** — name the parts that stay plain skin or it washes the body.
- **Side-profile camera for leg work**; depth and hip hinge are invisible from 3/4 front.
- `_qa.html` (`?set=review` for just-replaced pairs) is the fast way to check a batch.

**Earlier progress — 26 of 28 (2026-08-12):**
- ✅ **Thu · Arms (5)** · ✅ **Sat · Core (5)** · ✅ **Fri · Legs (3 of 5)**
- ⛔ **squats + lunges NOT wired** — generated art shows the athlete standing in
  both `-a` and `-b` (no movement), so they still use the 3D/SVG demos. Awaiting
  regeneration with the revised prompts (see "revised prompts" below).
- ⚠️ **Also still on old art, pending regeneration:** `decline-bench-press`
  (reads as an incline), `deadlift` (glow bleeds over the whole body),
  `lateral-raises` (end pose barely lifted — almost no visible range of motion).
- **Single-pose exercises:** Plank Hold and Farmer's Walk have only `-a` and render
  as a static image (`ANATOMY_SINGLE` set) — no crossfade.
- **`_qa.html`** in the repo renders a contact sheet of every pair side by side —
  the fast way to verify a/b order and pose contrast for a new batch.

**Revised prompt technique (2026-08-12)** — the recurring failure is the model
*under-executing the end pose*, so A and B look nearly identical. Fixes that work:
(1) **geometric anchors** not adjectives ("body forms a capital T, a level line from
dumbbell to dumbbell parallel to the floor" beats "raised to shoulder height");
(2) **glow containment** — name the parts that must stay plain skin, or the glow
washes over the whole body; (3) **contrast forcing** — state that the two poses must
differ dramatically; (4) **side-profile camera for leg exercises** — squat depth and
hip hinge are invisible from 3/4 front.

**Earlier progress — 13 of 28 (2026-08-11):**
- ✅ **Wed · Shoulders (4):** overhead-press, lateral-raises, upright-row, rear-delt-fly
  (a/b order correct as delivered)

- ✅ **Mon · Chest (5):** flat-bench-press, incline-bench-press, decline-bench-press,
  dumbbell-flyes, pullovers
- ✅ **Tue · Back (4):** deadlift (regenerated with the character), bent-over-row,
  one-arm-row, pullovers-lat
- ⬜ Remaining: squats, lunges (+ 3 replacements listed above)
- Wired via the `ANATOMY_ART` name→slug map in `index.html`; all verified loading, all
  defaulting to the Anatomy view, console clean.

**⚠️ IMPORT LESSON — a/b order:** 6 of the first 9 pairs arrived with `-a` and `-b`
reversed (the `-a` file held the *end* position), which would play every rep backwards.
They were swapped on import. **Always verify `-a` = start/stretched, `-b` = end/contracted
before committing new art.**

**Known issues (non-blocking, deferred):**
- Every image carries a Gemini ✨ watermark bottom-right. **Decision 2026-07-24: leave them
  for now** (the ANATOMY toggle pill covers most of it). A batch right-edge crop is the fix
  if it ever bothers us.
- `decline-bench-press` reads as an *incline* (head raised, mid-chest glow) and looks too
  similar to the incline pair — regenerate with "head positioned lower than the hips, torso
  angled downward" added to the prompt.

**Prompts:** full paste-ready per-exercise prompts live in `AI-ART-PROMPT-KIT.md`
(and are being delivered in chat day-by-day on request). File checklist lists all 27
remaining exercises / 52 images.

**OPEN QUESTION (undecided):** crossfade the two poses (current) **vs** show them
side-by-side like the reference screenshot.

## 6b. NEXT BUILD — v9 Calisthenics track (planned 2026-08-12, not started)

**Why:** the app currently only helps someone who owns dumbbells, a bench and two bars.
A bodyweight track makes the link useful to anyone — the main audience for a WhatsApp
share. Structurally cheap: the adaptation engine, workout mode, silent timers, GO screen,
wake lock and Fuel card are all equipment-agnostic. Only the exercise data and day names
swap.

### Decisions locked with the user
- **Audience: both** — full ladders spanning absolute beginner to advanced.
- **Pull movements: assume a doorway pull-up bar** (~£20), stated up front as the one
  requirement. Without something to hang from there is no honest pulling movement, and
  skipping pull builds a chest-dominant, back-neglected program. Table/desk inverted rows
  are the documented no-purchase fallback.
- **Two tracks coexist via a switcher in settings** (Weights / Calisthenics), next to goal
  and session length. Not separate day tabs, not a hybrid mode.
- **[REVISED 2026-08-28] 2D (and 3D, for free) ship now; anatomy art layers in later.**
  Originally scoped anatomy-art-only (see history below) so art generation wouldn't be
  blocking. The user reversed that: don't hold development on art arriving "over a
  period" — get the 2D stick-figure demo working now the same way the weights track
  works. Implemented: every pattern has a hand-authored 2D pose demo (`demo`/`rDemo` in
  the `CALIS` data — `rDemo[i]` overrides the pattern's default shape only for a rung
  whose body position genuinely differs, e.g. Wall Push-Up vs floor Push-Up, or Dead
  Hang vs a dynamic Pull-Up). Because the 3D rig consumes the *same* pose data as 2D
  (`pose3()` just spreads it through), 3D came along for free — the stage toggle now
  cycles anatomy → 3D → 2D per exercise exactly like the weights track, defaulting to 2D
  until `ANATOMY_ART` gets an entry for that exercise name. New static props were added
  for calisthenics-only equipment: `hbar` (doorway pull-up bar), `lowbar` (inverted row),
  `wall` (wall push-up / handstand), `dipbars` (parallel bar dip).
  Known simplifications, acceptable for a stick-figure demo, revisit only if it reads
  wrong in practice: **Side Plank** is drawn as a diagonal lean (the rig is a strict
  side-view, so a true perpendicular side-plank camera isn't representable) — same
  compromise applies to nothing else. **Bench Dip** shows the figure seated on the
  bench rather than clearly in front of it with hands behind. Some rungs deliberately
  *reuse* their pattern's default shape rather than getting a bespoke pose where the
  extra detail (single-arm, knee-on-ground, added weight) isn't very visible at this
  abstraction level — e.g. Archer Push-Up reuses Full Push-Up's shape, Weighted Pull-Up
  reuses Full Pull-Up's. The original "not worth it" reasoning below still explains why
  this wasn't done for v9.0 initially — it's a genuinely large hand-authoring task (~15
  new pose shapes, verified visually via a temporary QA grid, same as the art `_qa.html`
  workflow) — it just turned out to be worth doing once unblocking development mattered
  more than the effort. Also fixed in passing while testing this in workout mode: the
  in-workout header and the "day complete" screen were reading `W.day.name` (the weights
  label) instead of `dayLabel(W.day)`, so a calisthenics workout showed the weights-track
  day name (e.g. "Legs" on a Friday Shoulders session) — pre-existing since v9.0, unrelated
  to the pose work, now uses `dayLabel()` in both places.
  <details><summary>Original v9.0 reasoning (superseded)</summary>Anatomy-art-only for
  calisthenics. The 2D/3D engines run on hand-authored pose data per exercise (the bulk
  of the v1–v5 effort); authoring ~24 new poses for both engines was judged not worth it
  while anatomy art was the default everywhere. The stage toggle didn't render on
  calisthenics exercises.</details>
- **Progression ladders are the defining feature** — see below.

### Split (day colours are preserved, only labels/exercises change)
| Day | Calisthenics focus | Colour |
|-----|--------------------|--------|
| Mon | Push | coral `#ff5c7a` |
| Tue | Pull | azure `#4d9fff` |
| Wed | Legs | amber `#ffb648` |
| Thu | Core | violet `#a78bfa` |
| Fri | Shoulders | emerald `#34d399` |
| Sat | Full Body / Conditioning | cyan `#22d3ee` |

### The progression model
Each exercise is a **ladder of 4 rungs**, not a fixed movement. The user sits on a rung,
and the card shows the level name with ▲/▼ controls plus the graduation criterion
("3 × 12 clean reps → move up"). Rung choice is stored per pattern on-device, same
mechanism as the saved weights (`wc-level-<pattern>`).

**The goal setting drives the starting rung for free:** "get stronger" starts one rung
harder with lower reps; "tone & endurance" starts one rung easier with higher reps.

**This generalises back to the weights track later** — a ladder is a better progression
model than "add 2.5 kg", and is a strong v10 candidate.

### Exercise ladders (24 patterns × 4 rungs)
**R2 is the v9.0 standard rung** — deliberately chosen at the accessible end so a true
beginner can start on day one without hitting full push-ups or pull-ups immediately.

**MON · PUSH**
| Pattern | R1 easier | **R2 standard** | R3 | R4 advanced |
|---|---|---|---|---|
| Push-Up | Wall Push-Up | **Incline Push-Up** | Full Push-Up | Archer Push-Up |
| Chest Dip | Bench Dip, feet on floor | **Bench Dip, feet raised** | Parallel Bar Dip | Weighted Dip |
| Close-Grip Push-Up | Incline Close Push-Up | **Knee Diamond Push-Up** | Diamond Push-Up | Pseudo-Planche Push-Up |
| Wide Push-Up | Incline Wide Push-Up | **Knee Wide Push-Up** | Wide Push-Up | Feet-Elevated Wide Push-Up |

**TUE · PULL**
| Pattern | R1 easier | **R2 standard** | R3 | R4 advanced |
|---|---|---|---|---|
| Pull-Up | Dead Hang | **Negative Pull-Up** | Full Pull-Up | Weighted / Archer Pull-Up |
| Inverted Row | High-Bar Inverted Row | **Inverted Row, knees bent** | Inverted Row, legs straight | Feet-Elevated Inverted Row |
| Chin-Up | Flexed-Arm Hang | **Band-Assisted Chin-Up** | Full Chin-Up | Weighted Chin-Up |
| Scapular Pull | Scapular Shrug (standing) | **Scapular Pull from Hang** | Scapular Pull-Up | Weighted Scapular Pull |

**WED · LEGS**
| Pattern | R1 easier | **R2 standard** | R3 | R4 advanced |
|---|---|---|---|---|
| Squat | Box Squat | **Bodyweight Squat** | Bulgarian Split Squat | Pistol Squat |
| Split Squat | Static Split Squat | **Reverse Lunge** | Walking Lunge | Jump Lunge |
| Hip Hinge | Glute Bridge | **Single-Leg Glute Bridge** | Hip Thrust, feet raised | Nordic Curl (assisted) |
| Calf Raise | Two-Leg Calf Raise | **Two-Leg Raise on a Step** | Single-Leg Calf Raise | Single-Leg Raise on a Step |

**THU · CORE**  *(all four are timed holds → single image each)*
| Pattern | R1 easier | **R2 standard** | R3 | R4 advanced |
|---|---|---|---|---|
| Plank | Knee Plank | **Forearm Plank** | Long-Lever Plank | RKC / Weighted Plank |
| Leg Raise | Lying Knee Raise | **Lying Leg Raise** | Hanging Knee Raise | Hanging Leg Raise / L-Sit |
| Side Plank | Knee Side Plank | **Side Plank** | Side Plank, top leg raised | Side Plank with Reach |
| Hollow Body | Tuck Hollow Hold | **Hollow Body Hold** | Hollow Rock | Dragon Flag (negative) |

**FRI · SHOULDERS**
| Pattern | R1 easier | **R2 standard** | R3 | R4 advanced |
|---|---|---|---|---|
| Pike Push-Up | Incline Pike Push-Up | **Pike Push-Up** | Feet-Elevated Pike Push-Up | Handstand Push-Up |
| Handstand Hold *(hold)* | Plank Shoulder Hold | **Wall Handstand Hold, chest-out** | Wall Handstand Hold, belly-in | Free Handstand Hold |
| Bar Face Pull | Standing Band Face Pull | **High Inverted Face Pull** | Horizontal Face Pull | Feet-Elevated Face Pull |
| Plank Shoulder Tap | Knee Shoulder Tap | **Plank Shoulder Tap** | Feet-Wide Shoulder Tap | Feet-Together Shoulder Tap |

**SAT · FULL BODY / CONDITIONING**
| Pattern | R1 easier | **R2 standard** | R3 | R4 advanced |
|---|---|---|---|---|
| Burpee | Step-Back Burpee | **Burpee, no push-up** | Full Burpee | Burpee Broad Jump |
| Mountain Climber | Slow Mountain Climber | **Mountain Climber** | Cross-Body Climber | Sprinter Climber |
| Bear Crawl | Bear Hold | **Bear Crawl Forward** | Bear Crawl Fwd/Back | Lateral Bear Crawl |
| Superman Hold *(hold)* | Alternating Superman | **Superman Hold** | Superman with Arm Reach | Reverse Hyper Hold |

### Phasing (art cost is the constraint)
Every **rung** needs its own illustration, not every pattern — so the full 24 × 4 = 96
exercises would need ~180 images. Phase it:
- **v9.0 — the track ships.** R2 only: 24 exercises ≈ **43 images** (19 pairs + 5 holds).
  Fully usable program, track switcher, ladder UI present with R2 preselected.
- **v9.1 — easier rungs (R1).** Adds the true beginner on-ramp. ~43 more images.
- **v9.2 — harder rungs (R3, R4).** Serves advanced users and no-gym travel days.

### Build order for v9.0
1. Exercise dataset + ladder data structure + `wc-track` / `wc-level-*` storage keys
2. Track switcher in settings; day labels swap; Fuel card unchanged
3. Ladder UI on the exercise card (level name, ▲/▼, graduation criterion)
4. ~~Anatomy-only rendering path for calisthenics (hide the 2D/3D toggle)~~ — superseded
   2026-08-28: 2D/3D pose demos implemented for all 24 patterns instead, see decision above
5. Art batch (43 images) using the lessons in §6 — now layers on top of the 2D/3D demos
   per exercise as it arrives, rather than being the only view
6. Verify with `_qa.html`, ship day by day as before

## 7. Local preview workflow (see before deploy)
- **GitHub Desktop** (installed): File → Add Local Repository → `workout-coach-repo`. Use
  the Current-Branch dropdown to switch between `main` (live) and work branches; Changes tab
  to commit; Push/Fetch. Pushing a non-`main` branch does NOT deploy.
- **VS Code + Live Server** (install VS Code, add the "Live Server" extension): open the
  `workout-coach-repo` folder → open `index.html` → "Go Live" → previews at
  `127.0.0.1:5500`, matching exactly what would deploy.
- **Gotchas:** (1) never open `index.html` via `file://` (double-click) — the JS module and
  `assets/` won't load; always use a local server. (2) Dropping an image into `assets/`
  does NOT make it appear until it's wired into the `ANATOMY` map in code.

## 8. Backlog (parked — pending tester feedback)
- **Apple Health logging** via an iOS Shortcuts deep link (`shortcuts://run-shortcut`),
  iOS-only, one-time user-installed shortcut. No web API for HealthKit/Health Connect;
  native-app wrapper explicitly rejected.
- **Common-mistakes demos** — a "wrong form" toggle showing the error in red, then correct.
- **Warm-up / cool-down** as animated first-class items.
- **Slow-mo / scrub** control on demos.
- *(Calisthenics moved out of backlog — now planned as v9, see §6b.)*
- **Equipment substitutions + equipment criterion** (adaptive-plan v-next).
- **Experience-level criterion** (scales sets/complexity).
- **Skinned-mesh 3D body** (smoother than capsules) — was a v5.2 candidate.
- **"Share this day" infographic** button (each share markets the app).

## 9. Open questions / pending decisions
1. Anatomy view: **crossfade vs side-by-side** two poses.
2. Whether the **avatar** approach renders close enough to the approved deadlift, or
   requires regenerating the deadlift pair to match.
3. After v7 ships: does the 3D mannequin stay as a toggle option or get retired entirely?

## 10. Working docs index
- `PROJECT-SPEC.md` — this file (master record).
- `AI-ART-PROMPT-KIT.md` — full AI-illustration prompt kit, style block, per-exercise
  prompts, day-color table, file-delivery checklist.
- `V5-3D-PLAN.md` — the 5-session 3D-mannequin build plan (v5) with its status log.

## Changelog of this spec
- 2026-07-08 — created; captures v1–v6 (v6 live), v7 anatomy pilot + full AI-art decisions,
  URL change to thenovalayer, local-preview workflow, backlog, open questions.

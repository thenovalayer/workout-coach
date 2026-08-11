# Workout Coach — AI Illustration Prompt Kit (rendered anatomical style)

Goal: a visually consistent set of anatomical exercise illustrations (MuscleWiki
style) to replace the mannequin demos. **Two poses per exercise** (stretched +
contracted) so the app can crossfade them into a gentle motion loop.

## Recommended tool
Google **Whisk** (labs.google/fx/tools/whisk) or **ImageFX / Imagen 3** via Google
AI Studio. Whisk is best for *consistency*: generate the pilot figure once, then feed
that image back as a subject/style reference for every later exercise so the same body,
render, and lighting carry across all 28. Keep one "hero" approved image as the anchor.

## THE STYLE BLOCK (paste into every prompt, never change it)
> Semi-realistic 3D anatomical illustration of a single athletic adult male fitness
> model, lean muscular build, defined musculature, neutral mid-tone skin, clean-shaven,
> short dark hair, wearing plain black athletic shorts, no shirt, barefoot-style neutral
> trainers. Soft studio lighting from upper front, subtle rim light, gentle contact
> shadow on the floor. Rendered in a clean medical-illustration meets premium-fitness-app
> style, smooth shading, no outlines, no text, no labels. Solid dark charcoal background
> (#12151e), figure centered, full body in frame with even margin. Camera at chest
> height, 3/4 front-side view, consistent framing and scale across the set.

## Technical settings (keep identical for all)
- Aspect ratio **1:1 square**, min **1024×1024** (works for both standing and lying poses)
- Background: **solid dark charcoal #12151e** (blends into the app; no keying needed).
  If the tool offers clean transparent PNG, that's even better — say so and I'll adapt.
- One figure only, centered, same scale every image (full body visible with margin).

## Muscle highlight — USE THE DAY'S ACCENT COLOR (not red)
Each training day has its own accent color; the worked muscles must glow in that color.
**Image models are heavily biased to make "highlighted muscle" RED** — so we must force
the color hard: describe it as glowing LIGHT (not "highlighted muscle"), front-load the
color, repeat it, and negatively prompt red/orange.
> *"the [MUSCLES] glow with vivid [COLOR NAME] light, like bright [COLOR NAME] neon /
> bioluminescent illumination beneath the skin (color [HEX]); the glowing [COLOR NAME]
> areas clearly mark the worked muscles while the rest of the body stays natural skin tone.
> No red or orange anywhere."*

**Always append to the NEGATIVE prompt when forcing a non-red color:**
`red glow, orange glow, red highlight, warm-colored muscles, inflamed red muscles`

| Day | Focus | Highlight color name | Hex |
|-----|-------|----------------------|-----|
| Mon | Chest | vivid coral pink-red | #ff5c7a |
| Tue | Back | bright azure blue | #4d9fff |
| Wed | Shoulders | warm amber orange | #ffb648 |
| Thu | Arms | soft violet purple | #a78bfa |
| Fri | Legs | emerald green | #34d399 |
| Sat | Core | bright cyan | #22d3ee |

Deadlift = **Tuesday / Back → bright azure blue #4d9fff**.
Muscles → **erector spinae / lower back, gluteals, hamstrings, trapezius, forearms**

## NEGATIVE PROMPT (append or use the tool's negative field)
> text, labels, watermark, logo, multiple people, extra limbs, deformed hands, extra
> fingers, wrong joint bend, floating weights, cartoonish, low detail, busy background,
> gym equipment clutter, mirror, blurry, distorted anatomy

---

## PILOT — DEADLIFT (generate these two)

### Pose A — BOTTOM (stretched / start)
> [STYLE BLOCK] — The model performs the BOTTOM of a barbell deadlift: feet hip-width
> apart, shins nearly vertical close to an Olympic barbell loaded with large plates,
> hips hinged back and higher than the knees, back flat and neutral with chest lifted
> and proud, shoulders slightly ahead of the bar, arms fully straight gripping the bar
> just outside the knees, bar directly over mid-foot and close to the shins. The erector
> spinae / lower back, gluteals, hamstrings, trapezius and forearms glow with vivid azure
> blue light, like bright blue neon illumination beneath the skin (color #4d9fff); the
> glowing blue areas mark the worked muscles while the rest of the body stays natural skin
> tone. No red or orange anywhere. [TECH: 1:1, dark #12151e bg, 3/4 front-side, chest-height
> camera]

### Pose B — TOP (contracted / lockout)
> [STYLE BLOCK] — The SAME model at the TOP lockout of a barbell deadlift: standing tall
> and fully upright, hips and knees fully extended, glutes squeezed, shoulders pulled back
> and down, neutral spine, chest up, arms straight holding the Olympic barbell at mid-thigh,
> bar close to the body. Same muscles — erector spinae / lower back, gluteals, hamstrings,
> trapezius, forearms — glow with vivid azure blue neon light (color #4d9fff); no red or
> orange anywhere. [TECH: identical framing, scale, camera and lighting to Pose A — same figure]

### NEGATIVE (for both, blue-forcing)
> text, labels, watermark, multiple people, extra limbs, deformed hands, wrong joint bend,
> floating weights, rounded back, cartoonish, busy background, blurry, **red glow, orange
> glow, red highlight, warm-colored muscles, inflamed red muscles**

**Consistency tip:** generate Pose A first, approve it, then in Whisk use it as the
reference image for Pose B so the body and render match. Same for all future exercises.

---

## FULL 28-EXERCISE BATCH
For each: prepend the STYLE BLOCK, force the DAY COLOR on the muscle glow using the
"glow with vivid [COLOR] neon light… no red or orange" phrasing, add the blue/color-forcing
negative. Generate Pose A first, then use it as the reference image for Pose B so camera &
scale match. Files: `<slug>-a.png` (start/stretched) and `<slug>-b.png` (end/contracted).

### MON · CHEST · coral pink-red #ff5c7a
- **flat-bench-press** (chest, front delts, triceps): A lying flat on bench, elbows bent ~45°, dumbbells lowered to mid-chest · B arms extended pressing dumbbells straight up over chest
- **incline-bench-press** (upper chest, front delts, triceps): A on 30–45° incline bench, dumbbells at upper chest, elbows bent · B arms extended pressing up
- **decline-bench-press** (lower chest, triceps): A on decline bench (head lower), dumbbells at lower chest · B arms extended pressing up
- **dumbbell-flyes** (chest, front delts): A lying flat, arms open wide to the sides, slight elbow bend, dumbbells low (stretch) · B arms brought together above chest, dumbbells nearly touching
- **pullovers** (chest, lats): A lying on bench, dumbbell arced back behind the head, arms extended (stretch) · B dumbbell pulled over to above the chest

### TUE · BACK · azure blue #4d9fff
- **deadlift** ✅ DONE (lower back, glutes, hamstrings, traps, forearms)
- **bent-over-row** (lats, traps, biceps, rear delts): A hinged forward ~45°, flat back, arms hanging straight holding a barbell · B barbell pulled to the waist, elbows driven back, shoulder blades squeezed
- **one-arm-row** (lats, biceps, rear delts): A one knee & hand braced on a bench, other arm hanging straight holding a dumbbell (stretch) · B dumbbell pulled up to the hip, elbow high
- **pullovers-lat** (lats, chest): A lying on bench, dumbbell arced behind head, arms extended (lat stretch) · B pulled over to above the chest

### WED · SHOULDERS · amber orange #ffb648
- **overhead-press** (front delts, side delts, triceps): A standing, dumbbells at shoulder height, elbows bent · B arms extended pressing overhead
- **lateral-raises** (side delts): A standing, arms down at sides holding dumbbells · B arms raised out to the sides to shoulder height
- **upright-row** (side delts, traps, biceps): A standing, barbell at thighs, arms straight · B barbell pulled up to upper chest, elbows high above the wrists
- **rear-delt-fly** (rear delts, traps): A hinged forward, arms hanging, dumbbells together under chest (stretch) · B arms swept out to the sides and back, squeezing rear delts

### THU · ARMS · violet purple #a78bfa
- **ez-bar-curl** (biceps, forearms): A standing, arms extended down holding an EZ bar at the thighs · B bar curled up to the shoulders, elbows pinned to the sides
- **hammer-curls** (biceps, forearms): A standing, dumbbells at sides in neutral (palms-facing) grip, arms extended · B dumbbells curled up, neutral grip kept
- **skullcrushers** (triceps): A lying on bench, EZ bar lowered toward the forehead, upper arms vertical · B arms extended, bar pressed to lockout
- **concentration-curl** (biceps): A seated, elbow braced on inner thigh, arm extended holding a dumbbell · B dumbbell curled up to the shoulder
- **overhead-triceps-extension** (triceps): A standing, dumbbell held behind the head with both hands, elbows bent (stretch) · B arms extended overhead to lockout

### FRI · LEGS · emerald green #34d399
- **squats** (quads, glutes, abs): A deep squat, thighs parallel, chest up, holding dumbbells · B standing tall, legs extended
- **romanian-deadlift** (hamstrings, glutes, lower back): A standing tall holding a barbell at the thighs · B hips hinged back, bar lowered to shin level, soft knees, flat back (hamstring stretch)
- **lunges** (quads, glutes, hamstrings): A standing in a staggered stance, dumbbells at sides · B lunged down, both knees ~90°, front knee over ankle
- **bulgarian-split-squat** (quads, glutes): A rear foot elevated on a bench, standing tall on the front leg, dumbbells at sides · B lowered, front thigh parallel, rear knee dropping
- **calf-raises** (calves): A standing flat-footed holding dumbbells · B risen up onto the toes, full calf contraction

### SAT · CORE · cyan #22d3ee
- **plank-hold** (abs, obliques): SINGLE image — forearm plank, body in one straight line from head to heels on the floor
- **russian-twists** (obliques, abs): A seated V-position (torso leaned back, feet up), dumbbell rotated to one side · B dumbbell rotated to the other side
- **leg-raises** (abs): A lying flat on back, legs extended just off the floor · B legs raised to vertical (90°)
- **crunches** (abs): A lying on back, knees bent, shoulders on the floor · B shoulder blades curled up off the floor, abs contracted
- **farmers-walk** (forearms, traps, abs): SINGLE image — standing tall mid-stride, heavy dumbbells held at both sides, shoulders back

## FILES TO DELIVER (drop all into `workout-coach-repo/assets/`)
Two-pose exercises need `-a` (start/stretched) + `-b` (end/contracted).
Single-pose (isometric/carry) need only `-a`. JPEG is fine. Match these slugs exactly.

Mon · Chest: flat-bench-press-a/b · incline-bench-press-a/b · decline-bench-press-a/b · dumbbell-flyes-a/b · pullovers-a/b
Tue · Back: ✅ deadlift-a/b (done) · bent-over-row-a/b · one-arm-row-a/b · pullovers-lat-a/b
Wed · Shoulders: overhead-press-a/b · lateral-raises-a/b · upright-row-a/b · rear-delt-fly-a/b
Thu · Arms: ez-bar-curl-a/b · hammer-curls-a/b · skullcrushers-a/b · concentration-curl-a/b · overhead-triceps-extension-a/b
Fri · Legs: squats-a/b · romanian-deadlift-a/b · lunges-a/b · bulgarian-split-squat-a/b · calf-raises-a/b
Sat · Core: plank-hold-a (single) · russian-twists-a/b · leg-raises-a/b · crunches-a/b · farmers-walk-a (single)

Total: 27 remaining exercises → 52 images (25 two-pose ×2 + 2 single).
When all are in, I map them into the app's ANATOMY table in one pass, verify every
one, then we deploy the whole set together.

## QA CHECKLIST (before accepting each image)
- [ ] Same figure/style/lighting/background as the approved hero image
- [ ] Correct FORM (check against the app's form cues for that exercise):
      Deadlift → bar close to body, neutral/flat spine (NOT rounded), shins vertical at
      bottom, straight arms, hips & shoulders sensible
- [ ] Correct muscles highlighted, clean red-orange, rest natural
- [ ] Hands/fingers not deformed; weight not floating; single figure only
- [ ] Both poses clearly readable as the same movement's two ends

## Filenames to send back
`deadlift-a.png` (bottom) and `deadlift-b.png` (top). For the full set later:
`<exercise-slug>-a.png` / `-b.png`. I'll wire the crossfade + integration and, once the
pilot looks right in-app, scale this exact kit to all 28 exercises (I'll pre-write every
exercise's two-pose prompts + muscle list so you just batch-generate).

# Overload Tracker — notes for Claude

Personal workout + food tracker for one user (UK, iPhone, metric). Read this
before changing anything.

## Hard constraints (from the owner)

- **No extra cost, ever.** No paid APIs, API keys, servers, databases or
  subscriptions. Free tiers only (GitHub Pages, GitHub Actions on this repo,
  Open Food Facts, gov.uk open data, public CDNs).
- Keep it a **static site on GitHub Pages**: `index.html` (all app code: HTML,
  Tailwind via the Play CDN, vanilla JS), `sw.js`, `manifest.webmanifest`,
  `icons/`, `food-data/`. No build step.
- Data lives in the browser (`localStorage` key `pot.v1`). Any new field must be
  added to `seedState()`/`emptyFood()` **and** `migrate()` so old saved data and
  backups keep loading.
- Explain things in plain English; the owner isn't a developer. They like to
  talk ideas through first; for big changes to how targets are worked out,
  propose with a worked example and confirm choices before building.

## The owner

- Male, UK, iPhone (uses the Home Screen app daily), trains at a David Lloyd
  (commercial gym: machines, cables, plate-loaded, Smith, dumbbells).
- Training since Jan 2023, consistently for the last ~12 months. 5 days a
  week, up to an hour a session. **No squats or deadlifts** (never suggest them).
- **Hypermobile**: prefers machines over barbells; **no dumbbell presses**;
  dumbbell curls and lateral raises are fine. Upper body is the priority;
  doesn't love training legs (legs are already their best body part).
- Owns a **Fitbit Air** and prefers its look to the Instinct; asked about
  connecting it (Nov 2026). Not possible for free: the old Fitbit Web API was
  shut ~30 Oct–2 Nov 2026, and the Google Health API isn't onboarding new
  projects and needs restricted-scope review + a paid security assessment.
  Suggested: Fitbit by day, Garmin at night (readiness is all overnight
  data; only steps suffer), or a manual morning check-in box (offered, not
  built), or re-check if Google adds personal access.
- Wearables owned: Garmin Instinct 3 (recommended as the everyday device: free,
  long battery, sleep/HRV/readiness/steps), Apple Watch S10, Fitbit, and a
  Whoop whose subscription ends March 2027 (advised not to renew). Garmin
  syncs into the app via the Personal API (see Garmin section). Advised to ignore wearable calorie-burn
  figures and not eat back exercise calories; the weekly check-in uses the
  real weight trend.
- Lost ~30 kg overall (26 kg in 2026, mostly a big cut). Oct 2026: ~103.9 kg,
  goal 95 kg, now a **slow cut** (aim ~0.25–0.5 kg a week) while building
  strength. Food targets (Oct 2026): 2,400 kcal base, protein 170 g, fat 70 g,
  training-day split on with a 200 kcal gap (5 training days → +57 / −143).
- Knows they get complacent on the same split/app and get a motivation boost
  from change (Dec 2026). Advice given: change at natural points: partial
  refresh (same main lifts, new accessories) at Block 3 (from 21 Dec), full
  new split when the programme ends. They chose to leave it for now; they'll
  have rest days over Christmas, so the programme won't end 18 Jan exactly
  ("cross that bridge when we come to it"; since solved by Pause, 22 Dec). Don't change routines unasked.
- Gets discouraged by day-to-day water-weight swings (salt, carbs, new
  training). Reassure with the trend, not single weigh-ins; they turned on
  "trend only". Don't suggest cutting calories from a few days of data.

## Workflow

- Work on branch `claude/workout-tracker-progressive-overload-dteybv`, then
  push the same commit to `main` (the owner approved pushing straight to
  `main`; Pages deploys from `main`). Fetch/merge `origin/main` first: the
  weekly food-data Action commits there.
- The site is https://tobybrown02-stack.github.io/Gym-tracker/ (repo was
  renamed from gym-tracker to Gym-tracker).
- After a push the app shows an "update available" banner (it compares its own
  script text with a fresh copy), so phones pick up changes with one tap.
- Opening the app usually loads the new version directly (`sw.js` fetches the
  page network-first), so there's often no banner: the owner twice reported
  "no banner" when the phone was already updated. A toast "App updated ·
  version xxxxxx" now shows once when the version changes (`pot.ver` in
  localStorage).
- Settings shows "Version xxxxxx" (`appVersion()`, a hash of the script text), so
  the owner can confirm which version the phone runs; compute the expected value
  after a push to compare.
- Never put a literal closing script tag inside the main script (it ends the
  script block); the update check builds it from split strings.
- Update this file in the same commit as any feature change.
- `TRAINING-PROFILE.md` is a short, non-technical version (no app internals) the
  owner uploads to a normal Claude training project. Update it too when the
  split, programme dates, food targets or training rules change.

## Testing

No test suite is committed. Test with Playwright (preinstalled; `require('playwright')`):
- Tailwind's CDN is blocked in the sandbox: route `https://cdn.tailwindcss.com/**`
  to a stub (`window.tailwind={}`), or compile the `<style type="text/tailwindcss">`
  block with `npx tailwindcss@3.4.16` and inject it to check visuals.
  **Recompile after adding new classes**, or screenshots show a broken layout
  from stale CSS.
- `file://` works for most things; serve over `http://localhost` to test the
  service worker, offline mode and `food-data/` loading.
- Mock Open Food Facts (`search.openfoodfacts.org`, `world.openfoodfacts.org`)
  with `page.route`; the sandbox can't reach them.
- Use `page.clock.install({ time })` to test programme weeks, Mon/Tue recaps
  and deload weeks. `page.fill()` doesn't fire `change`; `blur()` the input
  to test the auto rest timer.
- Check at 390px wide (iPhone) in dark mode; screenshot and look.

## Look ("Volt", chosen 22 Nov 2026; replaced "Calm", which replaced "Plate")

The owner picked **Volt** from six Train-tab trials (Ink, Volt, Iron, Logbook,
Terminal, Ocean; scratch files only), applied to every screen, keeping the
light/dark switch.
- **Light/dark follows the iPhone** unless picked: the header moon cycles
  Auto → Light → Dark (`pot.theme` = 'light' | 'dark' | missing;
  `window.applyTheme()` in the head script also sets theme-color #050505 /
  #f4f5f0). The header sliders button opens the tabs on/off sheet.
- Palette by remapping Tailwind colours in `tailwind.config` (keep using the
  same class names): `slate` = neutrals (light 50–500 off-white/greys, dark
  400–950 near-black, bg #050505, cards slate-900 #131313); `indigo` = **lime**:
  400 #d4ff3a is the neon (buttons, rest timer, today ring; always with
  `text-slate-950` on it), 600/700 are olive for readable text on light
  (`text-indigo-600 dark:text-indigo-400`). White-on-indigo was swapped to
  black-on-lime everywhere. `emerald` = fresh green (done sets, "good"),
  `amber`, `violet` unchanged roles; rose = danger/over. Hand-written SVG
  charts use `style="stroke/fill: var(--accent)"` (olive light, lime dark).
- **Fonts**: Barlow Condensed (500–800) for h1/h2, `.display` numbers and
  `.btn-primary` (uppercase); Inter for body. Both from Google Fonts, cached by
  `sw.js` (the URL in `LIBS` must match the `<link>` exactly).
- Flat cards (`.card`/`.tile`: rounded-2xl, white or #131313, hairline
  border, no blur); the `.aurora` glow is kept in CSS but hidden.
- Header: lime rounded-square badge with a black dumbbell + "OVERLOAD".
  Home Screen icon (22 Nov 2026, owner picked "D" of four): black square,
  "OV" in lime Barlow Condensed 800 with a small off-white dumbbell under it
  (PIL; maskable drawn at 0.78 scale; icon links carry `?v=volt`). Changing
  it needs remove + re-add (back up first).
- Testing tip: Google Fonts are blocked in the sandbox; `npm pack
  @fontsource/barlow-condensed @fontsource/inter` and inject @font-face data
  URLs to see real type in screenshots.

## Today dashboard (Nov 2026)

New first tab **Today** (`view = 'home'`, `homeView()`, the default view).
It only appears when Garmin is set up (`garminOn()`; `render()` hides the nav
button and falls back to Train), at the owner's request, so the girlfriend's
phone (Apple Watch, no Garmin) opens on Train as before. An Apple Watch
version via a Shortcuts automation + "Sync Apple Health" clipboard paste was
proposed (Apple Health can't be read by websites) and not built;
the old Workout tab is now labelled **Train** (`view = 'today'`). Order:
readiness ring → "What's driving it" → readiness this week → sleep (stages)
→ today's training (Start / Continue / logged with watch time / rest day +
next session) → food → steps + weight trend. Starting a routine from here
switches to Train.
- **Readiness score 0–100** (`readinessScore(date)`): weighted parts, each
  0–100: sleep length (15 at 4.5 h → 100 at 8 h, averaged with Garmin's
  sleep score) ×30; sleep vs 7-day avg (−40 per hour short) ×15; resting HR vs
  28-day median (92 − 8.4 × bpm over) ×25; Body Battery ×20; HRV vs Garmin's
  range / median ×20 once available. Missing parts are dropped; needs sleep
  or resting HR. Levels (`scoreLevel`): ≥75 "Good to train", 60–74 "Okay to
  train", <60 "Take it easier". `readiness()` now takes its level from the
  score (flags stay as the reasons); Garmin `tr` still wins if it ever arrives.
  Worked example shown to the owner: 7h 24m, resting HR normal, BB 76 → ~82–90.
- **Every metric is tappable** → `metricModal()` (`modal = {type:'metric', k}`,
  tabs for readiness, sleep, rhr, hrv, bb, stress, steps): big number, 2–4 week
  bars (`dayBars()`, dashed average/normal line), averages, a plain-English
  explanation. Readiness shows each part's /100 and weight. Weight trend opens
  the existing weight modal; food rows open the nutrient breakdown for today
  (`dash-breakdown`).
- **Food card**: calories/protein double ring + rows for calories, protein,
  carbs and fat as "eaten / target" with "x left" or "x over" (owner asked).
- Uses today's Garmin day, or yesterday's if last night hasn't synced (says so).
- Selected tab chips in modals scroll into view (`data-sel`).

## Tabs on/off (Nov 2026)

The owner felt the app was getting heavy and is trying the **Vitalstat** app
for recovery, food and everything else "for the time being"; they want just
workouts, plan and calendar. Header sliders button → `tabsModal()`: switch
any tab off (`state.settings.tabs = {view: false}`; missing = on; Train is
always on). `tabVisible(v)` = on (+ Garmin set up for Today); `render()`
hides nav buttons and falls back to Train. Hidden tabs keep their data. With
Food off the Train tab drops the weight/calorie tiles. The Train-tab
readiness card always shows when Garmin is set up (owner asked, Dec 2026, after
learning Garmin never changes targets: readiness is advice only; RPE already
autoregulates; a "light day −5%" switch was offered and not chosen). The owner planned Train + Plan + History only. They were
advised to pause new features for 2–3 weeks, then trim what they don't use;
don't push more features unless asked.

## Programme document (Dec 2026)

The owner wanted the app to feel more "serious" (the plan builder felt
friendly and lightweight). A mock-up was approved after one correction: the
first draft quietly changed their workouts (sets, added calves, a superset):
**the document must show the plan exactly as it is; advice goes only in
"Coach notes", never into the plan.** Plan tab card (`docCard()`) → full page
`view = 'doc'` (`docView()`; nav highlights Plan; back ‹ → Plan). Generated
live, never changes routines. Sections: title (goal from
`state.planner.answers` / food profile, "Upper-priority" when upper groups are
grow and legs aren't), athlete tiles; 01 structure (12-week cells, block
table matching `progEx`, deload dates) or a set-up button; 02 weekly schedule
(`routineFocus`, `sessionMinutes`); 03 this week's sessions (each routine:
`routineEx` → `progEx` + `targetFor` for sets × reps, rest, Main/Acc tag from
`isMain`, primary muscles + equipment + "Next" target); 04 weekly volume
(`plannedVolume(…, true, true)` direct sets vs `docBand`: grow 12–20, normal
10–20, keep 6–12, arms 6–14 unless keep); 05 progression rules (per
`settings.progression`); 06 targets & checkpoints (trend weight and waist
start → now, main-lift est. 1RM before programme → latest via `docBest`,
12-week target ranges, check-in dates); 07 recovery; 08 coach notes
(suggestions only: under/over range, duplicates in a routine, sessions over
the time limit). Calendar weeks are date-based (rest days don't pause the
programme) unless the owner uses Pause (see Pause / unpause).

## Vitalstat-style features (Nov 2026)

The owner likes the Vitalstat app and asked for all four of its headline
features: photo meal logging + AI coach, wearable dashboard (= Today tab),
habit tracking, body composition / exertion. AI must stay free, so:
- **Claude bridge** (`claudeModal`, `modal = {type:'claude'}`; "Ask Claude" card
  on Today, button on the Food tab): **Copy today / this week**
  (`claudeSummary(scope)`: readiness parts, yesterday's exertion and habits,
  weight trend, body fat, today's plan, food vs targets or a 7-day table, then
  `CLAUDE_FORMAT` instructions and "My question:"). The owner pastes it into
  their Claude training project (Claude Pro, no API cost), adds a meal photo or
  question; Claude ends with an `OVERLOAD … END` block (`food | meal | name |
  g | kcal | P | C | F`, `note | text`). **Paste Claude's reply** reads the
  clipboard (or a textarea), `parseClaude()` tolerates code fences/units, shows
  the foods with ticks first (owner wants preview before saving), adds them as
  quick-add style entries (`foodId: null`, `src: 'claude'`, "(~450 g)" in the
  name) and saves the note to `state.coach = {text, date}` (shown on Today for
  2 days, dismissable). In-app AI via the Claude API (pennies, needs a card)
  or Gemini's free tier were offered and not chosen.
- **Habits** (`state.habits = {custom: [{id,name}], log: {date: [ids]}}`;
  `HABITS` defaults: alcohol, caffeine after 2pm, late big meal, stressful
  day, screens in bed, nap, sauna, travel; "+ Add" for custom): ticked on the
  Today tab for today or yesterday (`habitDay`). A day counts once anything
  was ticked or unticked (log entry exists, even empty). `habitImpact()`: per
  habit, next-morning readiness / sleep / resting HR on days with vs without
  (last 90 days, needs 3+ of each) → "What affects your recovery".
- **Exertion 0–100** (`exertion(date)`, Today card + metric tab): Banister
  TRIMP of the day's watch activities (HR reserve from resting HR and max HR =
  max(208 − 0.7 × age, highest seen)) + steps (10k ≈ 18), score = 100 × (1 −
  e^(−load/120)); <30 light, 30–59 moderate, 60+ hard. Strength sessions read
  moderate (HR drops between sets): explained in the modal. **Display only**:
  the owner chose to keep the fixed training-day calorie split rather than
  exertion-based "adaptive nutrition" (offered with a worked example).
- **Body composition** (Stats, `bodyCompCard()`, `bodyComp()`): body fat %
  from a smart-scale value logged in Measurements (`bf`, new field) or the US
  Navy tape estimate from waist + neck (+ hips for women) + profile height;
  fat / lean kg from the weight trend on that date; change since the first
  reading. Measures modal labels `bf` as % (`mUnit`).
- A Vitalstat MCP connection exists in Claude sessions; Vitalstat itself isn't
  connected to the app.

## How the app works

Tabs: Today (dashboard), Train (the old Workout tab), Food, Plan, Stats, Exercises, History (History also holds
Settings: bar weight, progression mode, storage, erase). Plus the plan builder
screen (no tab).

**Progression engine** — `predict(ex, date)` (call `targetFor()` in the UI):
- Working sets = sets at the hardest load (heaviest; least assistance for
  assisted machines); lighter sets are warm-ups and ignored.
- Sets can be marked warm-up (`s.warm`, tap the set number → "W"); they're
  ignored by `evaluate()`. Use it for "finding my weight" feeler sets.
- Per-set RPE (`s.rpe` select on every set row; replaced the old per-exercise
  `h.rpe`, still read as a fallback). Advice to the owner: rating just the
  last set is enough; rating every set is fine (only the last counts).
- **RPE formula mode** (`settings.progression`, default `'rpe'`; owner chose
  it, with 1%/week, RPE wave and "go heavier"): `rpePredict()` runs first in
  `predict()` for weighted (non-bodyweight) exercises whose last session has a
  rated working set. e1RM = w × (1 + (reps + 10 − RPE)/30) (`ratedE1`, the LAST
  rated working set only: earlier fresher sets would inflate targets;
  `rebase()` uses it too). After ≥2 earlier rated sessions the estimate is
  clamped to −5%/+2.5% of a reference = the median of the last 3 rated sessions, and not clamped at all when the jump is over 40% (bad data, e.g. a typo). Dec 2026 bug: the reference was just the previous session, so one typo (~28 kg for 8 kg on Dumbbell Lateral Raise) anchored the estimate and only decayed 5% per session, giving a 14 kg target. The owner found no weight over 10 kg, so it was a reps typo (~120 reps for 12; 8 × (1 + 122/30) ≈ 40.5): `e1rm`/`e1rmRpe` now treat reps over 30 as 30. Goal = e1RM × 1.01
  (`RPE_GROWTH`). Target RPE for the last set (`targetRpe`): programme weeks
  1/2/3 of each block → 8/8.5/9, else 8. Reps(w) = round(30 × (goal/w − 1) −
  RIR); choose the heaviest load within ±3 steps of last time that still
  reaches the bottom of the rep range; reps clamped to the range; same reps
  every set. Badge "RPE target".
- **Double progression** (fallback: no rated set, bodyweight/assisted/reps-only
  exercises, or the setting switched to `'double'`): every planned working
  set at the top of the rep range → up one equipment step, reps reset to the
  bottom; otherwise same load, beat last total reps by ≥1 (extra rep on the
  weakest set). RPE still nudges it: reps + (10 − RPE) ≥ top + 3 →
  "calibrate" up from est. 1RM (bottom of range at ~2 left) if that's more
  than one step; reps + RIR < bottom → calibrate down; RPE ≤ 7.5 → aim +2
  reps; RPE ≥ 9.5 → note that +1 is plenty.
- Steps: dumbbell 2 kg, machine 3 or 4 kg (per exercise), barbell 2.5 kg,
  bodyweight "add weight" 2.5 kg, "reps only" no step, "assisted" machine 3/4 kg
  with assistance going *down*. Use `harder(ex,a,b)` / `loadLabel(ex,w)` for
  anything load-related. `floorToStep()` for rounding down.
- Assisted machines (Nov 2026): the owner's own "Assisted Pull up" was saved as
  a normal machine, so 60–70 kg warm-ups looked like the best sets (they work
  at 40–45 kg). `fixAssisted()` in `migrate()` turns any exercise with
  "assist" in its name into bodyweight + `bwMode: 'assisted'` (history kept;
  lowest load = working sets, less assistance = progress). Assisted
  exercises now get warm-ups too (`warmupsFor`: ~1.5× and ~1.25× the working
  assistance, shown as "kg assist").
- Plateau: 3 sessions in a row without progress (heavier, more reps at the same
  load, or in RPE mode an RPE-e1RM gain >0.5%) → offer ~10% deload (more
  assistance for assisted). Logged deloads reset the count.
- Rest timer starts automatically on ✓ or when a reps box is committed
  (`change` event); 60 s after a warm-up, none mid-superset (`restAfterSet`);
  doesn't restart for the same set. iOS pauses it while the phone is locked.

**12-week programme** (`state.programme`, old ones in `state.pastProgrammes`;
the owner's own design): three 4-week blocks, weeks 1–3 build and week 4
deloads. Block 1 Base 10–15 reps; Block 2 Build 8–12 reps, +1 set on main
lifts; Block 3 Strength 5–8 reps on main lifts (rest ≥150 s), others 8–12.
Main lifts = `programme.main` (default: exercises hitting 2+ muscles), editable
from the Plan card ("Main lifts · Change"). `progEx(ex, date)` returns the
exercise with the block's range/sets/rest; it never changes the saved exercise
or routines. Use `targetFor(ex)` / `entryTarget(entry)` instead of `predict()`
in the workout UI. First session in a new rep range → `rebase()` picks the
weight from est. 1RM (bottom of range at ~2 RIR). Deload weeks 4/8/12: ~10%
lighter (more assistance), half sets, saved as `h.pdl`. Week 12 optional
rep-max test on main lifts (`entry.test` → `h.test`, one all-out set).
`predict()` skips pdl/test sessions and `plateau()` resets on them. Draft
`pdl` toggle: "Train normally today". Check-ins: week 0 at setup (the setup
form itself), then end of weeks 4/8/12 (weight, waist, feel, note; also written
to weight log/measurements); review compares trend weight, waist and e1RM vs
the last session before the start, with plain-English advice.

**Pause / unpause** (Dec 2026, owner asked; for Christmas, any time): "Pause"
on the Plan programme card (can be backdated up to 4 weeks), "Unpause" on the
Train banner and Plan card. `programme.pauses = [{from, to, week, resume,
anchor}]` (`to: null` = paused now, else first day back). While paused
`progWeek()` stays on `week`, `plannedRoutine()` is null (nothing "missed";
sessions can still be started), diet break and training-day calories are off.
On unpausing, `resumePlan()` suggests the same week, or the next one if at
least half that week's sessions were done; the owner can pick either. Shifts
are always whole weeks so Mon–Sun stays aligned (`anchor` = notional week 1
Monday); coming back with under half the week's sessions left makes that
programme week run to the following Sunday. Never compute programme dates
from `programme.start`: use `progWeek`, `checkinDate(w)`, `progEnd()`. While
paused those give dates "if back today". Pausing and unpausing on one day
removes the pause.

Owner's setup (before any pause; the real dates are on their phone): programme week 1 = Mon 26 Oct 2026. Deloads: weeks of
16 Nov, 14 Dec, 11 Jan. Check-ins due Sun 22 Nov, Sun 20 Dec, Sun 17 Jan
(Sunday is a training day: weigh in before training). The owner was briefly
confused that the starting check-in has no separate screen; offered a
"Starting point" summary after setup and declined.

**Current split (from 29 Oct 2026, `NEW_PLAN`, loaded by the "Your new plan
is ready" card → `loadNewPlan()`):** Push / Pull / Legs / Upper / Arms &
top-up, Wed–Sun, Mon/Tue rest (some weeks Mon/Wed rest; same order, use day
overrides). Designed with the owner: upper body is the priority (~2.5× leg
volume), legs one full day + top-up (they don't love legs; legs are their
best body part). **Hypermobility: machines first; no squats, deadlifts or
dumbbell presses** (dumbbell curls and raises are fine). Leg press / hip
thrust at RPE 8–9, never lock the knees; isolation machines can go to 9–10.
1 Push: Chest Press Machine, Pec Deck, Shoulder Press Machine, Dumbbell
Lateral Raise, Tricep Pushdown, Overhead Cable Tricep Extension.
2 Pull: Assisted Pull up, Chest-Supported Row Machine, Lat pulldown, Dumbbell
Rear Delt Fly, Preacher Curl Machine, Hammer Curl.
3 Legs: Leg Press, Hip Thrust Machine, Leg Extension, Seated Leg Curl, Hip
Abduction Machine, Seated Calf Raise.
4 Upper: Chest Press Machine, Chest-Supported Row Machine, Assisted Pull up,
Pec Deck, Shoulder Press Machine.
5 Arms, delts & top-up: Dumbbell Lateral Raise, Dumbbell Rear Delt Fly,
Dumbbell Curl (new), Tricep Pushdown, Leg Extension, Seated Leg Curl, Seated
Calf Raise (2 sets).
Main lifts: Chest Press, Shoulder Press, Chest-Supported Row, Lat Pulldown,
Leg Press, Hip Thrust. First week only: Push on Thu 29 Oct (Back & Biceps
was done Wed 28), then Legs, Upper, Arms. Loading keeps history, reuses old
routine ids (A→Pull, B→Push, C→Legs, D→Upper, E→Arms) and matches exercises
by name ignoring case/spaces/dashes (`normName`). Check at each programme
check-in that leg press / leg extension strength holds; if it drops over two
check-ins, add leg sets.
**The owner then edited the routines themselves (seen in screenshots 30 Oct
2026; their phone data, not in the code):**
1 Push (Wed): Chest Press Machine, Incline Chest Press Machine, Pec Deck (3),
Shoulder Press Machine, Dumbbell Lateral Raise (2), Tricep Pushdown.
2 Pull (Thu): Chest-Supported Row Machine, Assisted Pull up, Lat pulldown,
Dumbbell Rear Delt Fly, Hammer Curl, Preacher Curl Machine.
3 Legs (Fri): Leg Press, Hip Thrust Machine, Leg Extension, Seated Leg Curl,
Hip Abduction Machine ×2 (second is probably their old "Hip adductor",
renamed by mistake), no calf raise.
4 Upper (Sat): Chest Press Machine, Chest-Supported Row Machine, Assisted
Pull up, Pec Deck (3), Lat pulldown, Landmine Press.
5 Arms, delts & top-up (Sun): Dumbbell Lateral Raise, Cable Rear Delt Fly,
Tricep Pushdown, Leg Extension, Seated Calf Raise (2), Preacher Curl Machine,
Lying Leg Curl.
App estimates were 58–68 min (over the hour on 4 days). Advice given: fix the
duplicate / add calves back on Legs, trim Incline to 2 sets, superset
antagonist pairs on Arms. A one-tap "suggested fixes" card was built and
then **removed at the owner's request**: they make routine edits themselves,
so give advice, don't push routine changes unless asked. Their own Lat
pulldown / Assisted Pull up probably have Biceps marked as a main muscle.
Note: my first review wrongly said chest > back; the balance card was counting
a changed week (Push twice, no Pull). Always check which week a number is for.
Routines can set their own set count per exercise (`routine.sets = {exId: n}`,
carried into the draft as `entry.n`; use `entryEx()` / `routineEx()`).

Other people can use the app too (the owner's girlfriend): same URL, own
phone, separate data. The "new plan ready" card only shows for data with
workouts before 29 Oct 2026; new users should use the plan builder. Garmin
for anyone else would need their own repo/secrets (the job serves one person).
Costs explained to the owner: GitHub Pages free limits are 100 GB traffic a
month (soft) and 1 GB site; usage is a few MB a month; Actions are free for
public repos; nothing can bill without a payment method. Claude Pro usage
limits mean waiting, not charges (unless they turn on paid extra usage).

**Plan builder** (`view = 'builder'`, opened from the Plan tab card or an
empty Workout tab; `state.planner = {answers, plan, step, main, savedAt}`):
an 8-question questionnaire (about you, goal, experience, week/days/session
time, muscle priorities grow/normal/keep + leg days, gym & style, joints and
"never give me" list, recovery/lifestyle), then an **editable preview**
(rename, change weekday, swap exercise per slot, ± sets, remove, add) that
only changes anything on "Save this plan"; "Cancel plan" discards it. The owner
asked for: detailed personal questions, preview first, edit before saving,
able to cancel. Generator (`buildPlan()`): split from days (2–5, the routine
limit) × leg-day choice (`B_SPLITS`, `B_TEMPLATES`); each template is a list
of slots (`B_SLOTS`: chestPress, row, vPull, quad, lateral …) filled with the
best-scoring candidate (`bCandidates()`: own exercises first, recently logged
ones higher, then library; style/joint scores; `B_AVOID` and `B_JOINTS`
filters, gym type); compounds first; added while the session estimate fits
the time limit; then a balance pass moves weekly sets toward 14/10/6 per
muscle (grow/normal/keep) × a recovery factor (`bRecovery`: sleep, stress,
job, steps, cardio, experience, consistency, fat-loss goal; floor 0.7; max 4
sets/exercise only for 2+ years and good recovery). Main lifts = one per big
movement (`bMainLifts`). Saving replaces routines + weekly schedule (reuses
old routine ids by position), clears overrides from today, sets
`programme.main`, optionally copies age/height/weight to the food profile
(targets unchanged), keeps history/programme. With the owner's answers it
reproduces their current Push/Pull/Legs/Upper/Arms plan almost exactly.

**Session length:** `sessionMinutes(routine, date)` ≈ 5 min warm-up + per
exercise 1 min setup + (3 s/rep + 10 s) per set + rest after each set (15 s
inside a superset), using the programme's sets/rest. Shown on today's routine
(amber warning over 60 min, the owner's limit) and on Plan routine cards.

**Weekly recap:** `weekRecap(start)` / `recapHtml()`: sessions vs planned,
working sets and kg vs the week before, weight trend change, avg kcal/protein
vs targets, PRs (one per exercise), muscles under 10 sets. Shown on the Workout
tab on Mon/Tue (owner's rest days; "Hide" snoozes it) and on Stats for the
selected week.

**Muscle balance** (Plan tab, `balanceCard()`): planned working sets per
muscle (`plannedVolume(start, typical)`, programme sets/deloads included).
Defaults to "Your usual week" (weekly schedule, ignoring one-off day changes);
when the Plan week has changes a toggle shows that week too (`balanceMode`).
The owner was confused when it counted a changed week (Push twice, no Pull),
so it lists the sessions counted, counts **direct work only** by default
(primary muscle sets; owner asked for this after biceps showed 24 incl. ½
sets from rows; toggle `balanceDirect` adds helper ½ sets back; in direct mode biceps/triceps
use a 6–14 band since compounds already hit them; direct mode counts each
exercise for ONE muscle, `mainMuscle(ex)`: the library's first main muscle
when the name matches, else the first muscle marked main in `MUSCLES` order,
because the owner's own back exercises have Biceps tagged as main), labels Good/Low/High, and each muscle opens
to show which exercises its sets come from. Every muscle shown so untrained ones stand out; muscles
under 10 sets (not Core) get library suggestions (`fillers`, machines first,
never squats/deadlifts). **Muscle trend** (Stats, `muscleTrendCard`): 12 weeks
of done sets for one muscle (`statsMuscle`), deload weeks amber.
**Journey** (Stats, `state.body.journey = {kg, date, goal}`): all-time start
weight (also written into `food.weights` so charts span it), total lost,
5 kg milestones, goal ETA from the 4-week trend rate (`rate4w`).

**Exercise library** (`LIBRARY`, 161 entries, pipe-separated text: name |
equipment d/m/b/w(bodyweight + weight)/r(reps only)/a(assisted) | rep range |
start kg | primary | secondary | rest s). Includes UK commercial-gym machines,
plate-loaded, Smith and cable variants. Keep names unique and muscles within
`MUSCLES`; don't add more squat/deadlift variants.

**Other workout features:** routines (max 5) + weekly schedule with one-off day
overrides, warm-up ramp and plate calculator, notes, PRs, swap exercise,
supersets (`entry.ss`, remembered in `routine.links`), workout clock and
summary, stats (sets per muscle, volume, e1RM/best-reps chart, nutrition
summary, body measurements).

**Food:** targets from Mifflin-St Jeor × activity ± goal, protein ~2 g/kg when
cutting (1.8 otherwise), fat ≥25%, carbs the rest. Optional training-day
calories: the setting is the *gap* between training and rest days, split
around the target so the weekly total is unchanged (owner explicitly wanted
e.g. 2,400 → ~2,450/2,250, not a big rest-day cut). Recipes, saved meals,
barcode scanning (Oct 2026: own camera loop + `BarcodeDetector`, native if it
supports EAN-13, else the free `barcode-detector` ponyfill = ZXing WebAssembly
from jsDelivr, cached by `sw.js`; EAN check digit + two matching reads before
accepting; html5-qrcode was dropped because it misread/failed on iPhone), water, weight trend (EMA, 10%/day).
**Weekly calorie check-in** estimates maintenance from 3 weeks of intake +
weight trend, max ±200 kcal/week. It needs ≥10 days of ≥800 kcal logged in the
last 21 and ≥4 weigh-ins spanning ≥10 days. It only *suggests*; the owner taps
to accept (fully automatic updates were offered, not chosen).
**Diet break** (`prefs.dietBreak`): in programme deload weeks `baseTargets()`
raises calories to `maintenanceKcal()` (latest check-in TDEE ≤35 days old,
else the formula), as carbs; the training-day split still applies on top.
Weekly check-ins pause during the break week and the week after (water
weight). **Protein ideas** card on the Food tab (today, when ≥15 g protein
and ≥100 kcal left): foods eaten in the last 4 weeks (as usually logged),
favourites and saved meals that fit the calories left, sorted by protein per
kcal; one tap adds them to the meal for the time of day.
**Nutrient breakdown** (Nov 2026, owner asked): tapping the kcal ring, a
macro bar or a small tile (fibre, sugars, saturates, salt) on the Food summary
opens `breakdownModal()`: that day's foods ranked by how much of the nutrient
they gave (`nutrientBreakdown()`, same food grouped across meals), with % of
the day's total, meals and grams; tabs switch nutrient.
**Trend only** (`prefs.trendOnly`, toggle on the Food weight card): after
logging, the day's reading is hidden everywhere (card, history list, chart
dots via `weightChart(pts, hide)`); only the trend is shown.
**Weekly budget** (Food tab, `weekBudget`): Mon–Sun sum of `targetsFor()`
vs eaten; past days under 800 kcal count as on target; shows kcal under/over
so far and the per-day adjustment for the rest of the week. Info only: daily
targets never change.

**Macro calculator** (Food tab button → `macroCalcModal`): general-purpose,
for other people (the owner wanted it for their girlfriend). Mifflin-St Jeor ×
activity, goals −750…+500 kcal, protein 1.6–2.2 g/kg (of goal weight when
that's lower), fat 25/30/35%, floor 1,200/1,500 kcal; cm or ft/in, kg or
st/lb. People can be saved (`state.food.calcPeople`), copied as text, or
applied as your own targets ("Use as my targets", with a confirm). It never
touches your targets otherwise.

**Food data:** `food-data/uk-products.json` (~30k most-scanned UK products from
the Open Food Facts export) and `food-data/uk-cofid.json` (gov.uk CoFID 2021)
are rebuilt every Monday by `.github/workflows/food-data.yml` running
`scripts/build_food_data.py` (manual run supports `cofid_only`). The app
searches them offline first, then falls back to live Open Food Facts search
(rate-limited ~10/min; results cached a day). `UK_FOODS` in `index.html` is a
small hand-made list of common basics with portions (approximate values).

**Data safety:** backups via the iPhone share sheet (History → Back up),
weekly reminder, restore prompt in a fresh Home Screen app (Home Screen apps
on iOS have separate storage from Safari), storage meter (~5 MB Safari limit).

## Garmin (Personal API, Oct 2026)

Garmin opened a **Personal API key** to individuals (~21 Oct 2026; created at
connect.garmin.com/app/settings/personalApiToken, shown once, user picks the
expiry). Token: `POST https://personal.connectapi.garmin.com/personalapitoken-service/personal-api/personal-api-key/token`
with `Authorization: ApiKey <key>` → access token valid 24 h. Data calls use
`Authorization: Bearer <token>` on the same host. Paths used (from a public
client library; query names are best guesses, parsers dig for known fields):
`/usersummary-service/usersummary/daily?calendarDate=` (steps, resting HR,
stress, Body Battery), `/sleep-service/sleep/dailySleep?date=`,
`/hrv-service/hrv/daily/{start}/{end}`. Range limits ~28–32 days (HRV 367).
**Garmin blocks browser calls (no CORS: the phone showed "blocked token"),
so the data comes via GitHub Actions**: `.github/workflows/garmin.yml` runs
`scripts/garmin_sync.mjs` (Node 22, no deps) every 2 hours 04:41–22:41 UTC and
on demand. It uses repository secrets `GARMIN_API_KEY` and `GARMIN_PASSPHRASE`,
fetches the last few days (first run 28), merges with the previous file and
writes `garmin-data/garmin.enc.json` **encrypted** (AES-256-GCM, key from the
passphrase via PBKDF2-SHA256 210k, random salt/iv; the repo is public). It
also stores Garmin's reply starts (`log`) and any `error` inside the
encrypted file; the public Actions log only prints statuses. The app
(History → Settings → Garmin) stores the passphrase only in
`localStorage['pot.garminPass']` (not in backups), downloads the file
(`sw.js` never caches `/garmin-data/`), decrypts with WebCrypto
(`garminDecrypt`) and merges into `state.garmin.days[date] = {sleepH,
sleepScore, hrv, hrvLo, hrvHi, hrvStatus, rhr, bb, stress, steps}` (~1 year).
Checks on open at most every 30 min (`garminAutoSync`); `state.garmin.lastSync`
= when the job fetched, `checked` = when the app looked. The first, direct
version stored the key in `pot.garminKey`; it's now deleted on load.
Data paths are best guesses: if numbers are missing, read the log in
"Show details" and adjust both `garmin_sync.mjs` parsers.
Passphrase reset (Nov 2026, owner forgot it; secrets can't be read back):
update the `GARMIN_PASSPHRASE` secret, run the workflow, wait for Pages to
publish (a few minutes; until then the old file says "wrong passphrase"),
then enter it in the app (the app saves it even when decryption fails). The
job's "Rebuild GitHub Pages" step now sleeps 15 s first: once it rebuilt the
previous commit, so new data wasn't published. A scheduled run on 11 Nov was
cancelled by GitHub (no runner for 15 min, no logs): not an app fault.
Watch workouts (Dec 2026 probe; manual run with input `probe_sets`, prints only
counts/field names to the public log): with the personal key,
`/activity-service/activity/{id}/exerciseSets` and `/splits` are 404;
`/details` is 200 but only HR/time/Body Battery series; **the original file
works**: `/download-service/files/activity/{id}` with `Accept: */*` (other
Accept values give 406) returns a ZIP with the FIT file. `unzipFirst()` +
`fitSets()` in `garmin_sync.mjs` read FIT "set" messages (global 225: type,
reps, weight/16 kg, category, workout step index). The owner's recent
strength activities have just 1 set record, because they start a strength
activity and never press the button between sets. **Sending workouts with the
personal key is impossible** (Dec 2026 test): every workout/calendar path
returned 404 (`POST /workout-service/workout(s)`, `GET /workout-service/workouts`,
`/workout-service/schedule`, `/calendar-service/...`, `/training-api/workout`);
that probe was removed again. Pushing workouts to the
watch is possible via the freddy connector in Claude chats (Garmin strength
steps with reps + weight); doing it from the app would need the phone to hand
its plan to the GitHub job (e.g. a GitHub token in the app). Discussed with
the owner, not built.
First real run (30 Oct 2026): token, daily summary, sleep (incl. stages) and
activities all 200. HRV 200 but `lastNightAvg`/`baseline` null, status "NONE",
feedback "ONBOARDING" (Garmin needs ~3 weeks of nights). Training Readiness
404 NOT_FOUND for personal keys, so the job no longer requests it; the app
code for it is kept dormant.
Added Oct 2026 (owner chose 1–3 of 6 offered): Garmin **Training Readiness**
(`/metrics-service/metrics/trainingreadiness/{date}` → `tr`, `trLevel`,
`trNote`; when present it sets the readiness level: ≥50 good, 25–49 mid,
<25 low, app checks become reasons; ring on the Stats card), **sleep stages**
(`deepM/lightM/remM/awakeM`, Garmin `needM`; `sleepStagesHtml`), and **watch
gym sessions** (`/activitylist-service/activities/search/activities?startDate=&endDate=`
→ `state.garmin.acts` [{id,date,time,type,name,mins,avgHR,maxHR}];
`watchSession(date)` = longest strength-type activity; `routineForDay(date)`
guesses the routine by exercise overlap; shown on Stats (real vs estimated
minutes), History day headers (⌚) and Plan routine cards (last 3 real times)).
The owner should start a strength activity on the watch each session.
Not chosen: intensity minutes, VO2 max trend, recovery time. Advised against:
watch calories, SpO2/respiration, Training Status/load.
Owner wears the Instinct 3 to bed; no Garmin scale (weight stays in the app).
Features: the Today dashboard and its readiness score (see "Today
dashboard"); Train-tab readiness card (`readiness()`: reasons = sleep < 6 h or
>1.25 h under 7-day avg, HRV under Garmin's baseline or 0.9 × 28-day median,
resting HR ≥ +5 vs 28-day median, Body Battery < 30; level from the 0–100
score, shown with it; advice only, never changes targets); Stats "Garmin
recovery" card (6 tiles + 4-week steps bars with weight-trend line); weekly
recap "Garmin avg" line; programme check-in review shows 4-week averages vs
the block before.

## Home Screen widget (Dec 2026)

The owner asked for an iPhone Home Screen widget "that works with" the app.
Built as a **Claude iPhone widget** (Claude app, iOS 26.4+), artifact
"Overload Today": https://claude.ai/artifact/R8rDF94bwuciHNUBEw6Y6w (made with
the iphone-widget-builder skill; source kept only in that artifact, not in
this repo). It **cannot read the app's data** (localStorage on the phone), so
it hard-codes the plan: programme start 26 Oct 2026, deload weeks 4/8/12,
check-ins, weekday → session (Wed Push, Thu Pull, Fri Legs, Sat Upper, Sun
Arms) with the owner's edited routines and set counts, block rep rules. Shows
today's session or rest + next, week/block, a 12-week lime bar, "x of 5 this
week" from its own Log tick (state per day, separate from the app's history),
and the session's exercises in large; Lock Screen and Control too. It doesn't know
about Pause: after the owner unpauses, its dates need shifting. If the
owner changes routines, days or programme dates in the app, the widget's
constants need updating to match.

## Ideas not done yet

Offered to the owner and not chosen (yet):
- Garmin extras: weekly intensity minutes (NHS 150), VO2 max trend, Garmin
  recovery time. (Training Readiness isn't available to personal keys.)
- Shareable workout summary image; share a builder plan as a code; records
  board with milestone badges.
- Keep the screen awake during a workout (Wake Lock API) so the rest timer
  can alert; iOS pauses web timers when locked.
- Pinned per-exercise notes (seat height, machine, cue) shown every session.
- Exercise demo links (free YouTube links).
- Manual steps tracking alongside the weight trend.
- Fully automatic weekly calorie updates (keep the 200 kcal cap).
- "Copy the whole day" for food.
- CSV export of workouts and food.

Advice given (Nov 2026, chat only): the friend's app quiz with "build
muscle" first gave 3,050 kcal (+200 over its 2,850 formula maintenance),
185 g protein, 385 g carbs: explained it's a lean bulk, wrong for the 95 kg
goal; with "lose fat" it gave ~2,350, matching this app. High-fibre bars
(e.g. date-based) before training: fine 1.5–2 h before if ~8 g+ fibre;
plain dates, banana, rice cakes closer to the session.

Not possible or advised against:
- Apple Health sync: needs a native app. (Garmin is done via the Personal API.)
- Push notifications — need a server; not possible for free here.
- Progress photos stored in the app — would blow the ~5 MB storage and
  backups; the owner keeps them in the Photos app.

## Tally fun money tracker (`budget/`, Nov 2026)

Started (23–24 Nov 2026) as a full pay-month budget app copied from the
owner's Google Sheet (budget lines, payday auto-logging, pots with targets,
pay month review, bank CSV import, subscriptions list). The owner then found
it "all over the place and overwhelming" and chose to make it **just a fun
money tracker**; the Google Sheet stays their budget. That full version is
in git history (commit before "Tally: simplify to fun money only") if ever
wanted again. Don't re-add budget features unless asked.

At https://tobybrown02-stack.github.io/Gym-tracker/budget/ (own Home Screen
icon, own `sw.js` scoped to `budget/`, own manifest/icons; the gym `sw.js`
ignores `/budget/`). Free, static, no build, plain CSS (no Tailwind), data in
`localStorage['tally.v1']`; new fields go in `seedState()` and `migrate()`.
Own look: off-white / near-black, periwinkle accent, tally-mark icon (PIL).
- **Pay month** = 24th to 23rd, moved to the last working day before for
  weekends / England & Wales bank holidays (`payday()`); key 'YYYY-MM' of
  the month payday falls in; label "Nov 26".
- **Fun money amount** is typed on payday: `S.allow[period]`; Home shows a
  "Payday! How much fun money" card (prefilled with last month's amount, or
  `funHint` 200.74 for migrated data) until set. Jan 27 onwards the owner's
  sheet has £249.71 (car insurance payments end).
- Purchases: `{id, d, t, amt (refund < 0), payee, fun, skip, card, note,
  src}`. Fun money = `t.fun` (category id); `t.skip` = "Not fun money"
  (hidden in a collapsed list on Spending); neither = "To sort". Categories
  (owner's): Eating out, Takeaway, Drinks & socialising, Clothes, Tech &
  gadgets, Hobbies, Entertainment, Books & media, Other (editable).
- Home: fun money left + £/day to payday, one task card (to sort, else Get
  Apple Pay purchases), "Where it's gone" by category, 4 recent. Tabs: Home,
  Spending, +, Settings.
- **Apple Pay capture**: Shortcuts automation **Apps → Wallet** ("When I tap a
  Wallet Card or Pass", Automation on, Notify off) → **Append to Text File**
  `TALLY;Current Date;Amount;Merchant;Card or Pass` (variables from the bar
  above the keyboard: Current Date, then Transaction → property) to
  `Tally inbox.txt` in the Shortcuts folder, Make New Line on; run once with
  ▶ to grant folder access (the file didn't appear until then). "Get Apple
  Pay purchases" tries the clipboard, else the Files picker / paste box.
  Lines de-duplicated by hash (`seen`); shops learn 'fun:<id>' or 'skip'
  (`rules`, fuzzy `ruleFor()`). Owner set this up 24 Nov 2026.
- **Send to my budget** (Spending tab → `exportSheet`): totals by category,
  "Copy for Google Sheets" (tab-separated rows: Date, Where, Category,
  Amount, then category totals, total, fun money, left over; pastes into
  cells) or a CSV file via the share sheet.
- Settings: fun money amount, categories, "How to" sheets (Apple Pay setup;
  reminders = two Shortcuts Time of Day automations with Show Notification:
  daily evening, and monthly on the 23rd to send fun money to the budget),
  pay day, look, backup/restore/erase.
- `migrate()` `mig.v3` converts the full-budget data: fun-line purchases keep
  their category, other categorised ones become skip, payday auto/sweep
  entries are dropped, non-fun rules become 'skip'. Old keys (lines,
  overrides, subs…) are left in storage unused.

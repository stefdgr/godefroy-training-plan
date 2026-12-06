# Project context (handoff from the claude.ai chat, 16 Nov 2026)

## Athlete
- Stef, Erpe-Mere (East Flanders, BE). Runs and cycles; trains 6 of 7 days. 184 cm, ~88 kg.
- Finished Dodentocht 100k (14 Aug 2026, 12h35) on the SWAP Champion 100k–100 mile plan. Gripe with that plan: it got boring late in the block because there were too few hard sessions. Fix: up to 2 hard sessions a week (run + bike combined), each one scheduled.
- Wants direct, concise feedback. Distances in km.

## Races & goals
- **Dendermonde Loopt 16k**, Sun 14 Mar 2027: sub-1:10 (4:22/km).
- **Godefroy 75** (Trail Godefroy Bouillon), Sat 5 Jun 2027: 75 km, 2,532 m D+, 06:00 start, last finish 21:00, 7 aid stations, drop bags, headlamp mandatory. Goal: finish strong. No GPX yet.

## Physiology (as of Nov 2026)
- Running LTHR 160 (Garmin). Threshold pace ~4:24/km (20′ at 156 bpm, 3 Nov). Lactate test Jul 2025: AeT 143 bpm, AnT 158 bpm @ 12.8 km/h.
- Watch HR zones set as % of LTHR so they follow Garmin's auto-updates. Update the "now" values on the page at check-ins, but only when a recent workout confirms the change.
- Bike FTP: provisional ~250 W outdoor. Zwift test said 219 W, contradicted by 1h42 at 241 W NP outdoors. Indoor test planned on a bad-weather Saturday, Dec–Feb; pair the bike's own power meter in Zwift for it.
- HRV range drifted down from 69–86 (Aug) to 63–79 (Nov). RHR normally 40–43.

## Plan decisions
- Base W1–9 · 16k block W10–18 · trail block W19–30 (adapted from SWAP Champion 50k–50 mile, low end of the ranges, in km).
- W19 is a recovery week after the 16k, with a weekend ride. W20 Sunday defaults to a ride (avoids a jump from 30 to 65 km).
- Long runs in the 16k block (18–24 km) are deliberately above what a pure 16k plan needs, to bridge into the trail block.
- Longest run: Bouillon recon, 6 h on the race course (~38–42 km), W26 Sat 8 May. Decided 16 Nov 2026: time-based recon instead of a 45–50 km Big Day in Flanders (more specific, less costly). Sunday after it defaults to a 2 h easy ride.
- 10k tune-up race or solo time trial on Sun 14 Feb (W14), replacing the 20 km long run: 42:30 or faster puts sub-1:10 on track (decided 16 Nov 2026).
- Downhill durability: the W23 (Flemish Ardennes 28 km) and W28 (27 km) long runs end with 6–8 fast, controlled descents. An Ardennes back-to-back in W24 is too far for Stef.
- Trail block ramp: W21 and W25 Sundays default to an easy ride (W21 54 km, W25 55 km) to smooth the jump from the 16k block and give a lighter week before the recon.
- Strength B from W19: step-downs every week (superset with calf raises), split squats 2 rounds. Stef keeps short ~20′ sessions on Mon/Wed/Fri; don't move them.
- Strength around the 16k (6 Dec 2026): W17 (Sharpen) A Mon + B Wed, no C; W18 (race week) A Mon only.
- Stef keeps the flat speed sessions (600s/800s) in the trail block: variety prevents bore-out.
- **Open:** the 16k block hasn't been checked against the SWAP half-marathon/marathon and 5k/10k plans yet.
- Bike day alternatives (Dec 2026, replaces the old bad-weather rule): every bike day has an "Alternative" button, and the Overview has a table per ride type (`#bike-alt`). Wed easy ride → run ½–⅔ of the time, Z1, flat, no strides. Sat easy ride before the long run → run 30–40′ max; before a ★ long run trainer or skip. Sat bike quality → trainer ERG, or 40′ easy run, never running intervals. Sun ride after the long run → run only where the plan offers it (W20, W21, W26), else trainer or rest. Trainer ≈ 75% of the ride time. One run swap a week, none in deload weeks. Short on time: 30′ easy run, don't make up the rest. Built in `src/render.py` (`alt()`).

## Terrain
- Keiberg (near home): ~20 m climb, ~60 s. Good for strides and short hill repeats; too short for 2.5–5′ uphill threshold reps.
- Steenberg: 5 min drive. Flemish Ardennes: occasional trips.
- Incline treadmill: Stef will join a gym for Mar–May (needs ≥15% incline, no time limit). Use it for the uphill threshold sessions (W22, W25: SWAP original 6–10×5′ at 8%) and the Thursday Z2 hill sessions at 10–15%. **Waiting on:** the gym's max incline.

## Strength
- Physio (bike fit by a Bora-Hansgrohe physio) screening: feet point outward; flat feet with the ankle rolling in; kink in the Achilles; shoulder blades lifting off the ribs; thoracic kyphosis; reduced ankle/knee/hip mobility; tight hamstrings, quads, adductors, glutes, iliopsoas, TFL, gastrocs and piriformis; hamstrings dominant over glutes; squat shifts away from the right side. Stef struggles to activate his right glute, his core is weak, and he has a history of adductor and hip flexor problems. Bunionettes on both feet, with pain under the 5th metatarsal head.
- Equipment: dumbbells 2×5 kg and 1×10 kg, 20 kg kettlebell, mini/loop bands and a long band, power tower, foam roller, lacrosse ball, balance board, slant boards. No exercise ball.
- Principles: Kyle Long (Reddit): objectives first, start simple, progress monthly, 2 fixed sessions + 1 optional. Tough 21 (Jeff Browning): timed format; but skip its combination moves because the goal is control.
- Sessions on the page: A Mon (fixed), B Wed (fixed), C Fri (optional, 40″/20″ circuit). All physio exercises included (clams merged into side plank + clam, banded bridge into bridge + knee opening; several adapted to the available equipment).
- Lesson learned: don't swap exercises reactively one at a time. Rework a session as a whole against the findings and the equipment.
- **Foot tab** (16 Nov 2026): session F, ≈23′, barefoot, 3× a week in the evening (e.g. Tue/Thu/Sun, not the evening before the long run). Blocks: release (foam roll calves, which the physio advised, plus a lacrosse ball on the arch and heel), mobility, foot core, arch and calf, balance. Evidence: Taddei 2020 foot-core RCT in runners (3×/wk, 20–30′, injuries 33% → 14%), Kulig 2009 (tibialis posterior: resisted foot adduction, eccentric best), calf stretching for flat feet, Cooper 2020 bunionette review (wide toe box; no evidence that exercise fixes a bunionette). Not on the week cards yet.
- **Next up:** stretching/ROM routine, plyometrics, isometrics.

## Nutrition
- **Nutrition tab** (18 Nov 2026): built from the "Nutrition deep dive" doc (17 Nov 2026), all 8 proposed changes applied. Daily eating table with kcal and macros by day type, around-session timing (dairy before long rides, optional collagen + vitamin C before strength/hill sessions), fuelling during training (60–90 g/h; 90–100 g/h from W25), gut training with one session a week at target dose from W19, race-day plans for the 10k/16k and Godefroy 75, troubleshooting, blood tests (Dec, mid-Mar, early May; ferritin > 50, vitamin D 75–125 nmol/L) and supplements. Print: training, race day, checks, fuel log.
- **Daily calories** (Stef's corrected figures): ≈ 2,800 kcal without training, 3,600–3,800 on easy days, 5,000–5,500 on long days. Not 45 kcal/kg FFM as a baseline.
- **Per-day macros on the today card only** (Overview; Stef 18 Nov 2026: not on every day of the plan; 19 Nov: Today card is a moss-green hero card (dark on race days) with a C/P/F energy bar), computed in `src/render.py` (`macros()`): kcal = 2,800 + 88 kcal/km run + 10 kcal/min ride (12 for bike quality) + 100 for strength A/B. Protein 160 g; fat 25% of kcal, min 90 g; carbs fill the rest (they include fuel during the session). Day before the 10k/16k: carbs ≥ 7 g/kg. W30 Thu + Fri: carb load 800 g, fat 70 g. Godefroy race day links to the race plan instead.
- Open: Godefroy aid-station menu and gap distances (no GPX yet).

## Rules on the page
- Max 2 hard sessions a week (both sports). Easy = run HR < 143, ride < 75% FTP.
- ★ sessions are never swapped. A missed session is dropped, not stacked.
- Morning HRV check: Balanced = train as planned; one low night or RHR +3 = low end of the reps; LOW status, RHR +5 or sleep < 70 = quality becomes easy. The day after a night out is always easy.

## Tools
- The site is an installable app (PWA, 19 Nov 2026): add to home screen for full-screen use; it works offline from the last copy it loaded and reloads when reopened on a new day. Status and navigation bars use the page background (Stef: no green bars). Swipe left/right switches tabs. Phase 2 (push notifications: morning session/macros, strength reminders) needs a scheduled Cloudflare Worker and web push; VAPID keys go in Worker secrets, never in this public repo.
- Garmin Connect MCP (read-only): activities, HRV, sleep, RHR, zones. Lap data isn't available through it.
- **Recovery tiles** (Overview, 19 Nov 2026): HRV, Sleep, Resting HR under the Today card. HRV in Garmin style (status, 7-day avg, zone bar, 4-week dots); sleep (20 Nov) as score + stage hypnogram traced from a Garmin screenshot (connector has no per-minute stages); RHR vs 7-day baseline (prior 7 days' mean; +3 elevated, +5 high) with zone bar and 7-day dots. An 8-week RHR trend was sketched and rejected. Neutral slate, muted status colours, no green/red framing. The Today card colour follows the session type. Data is a fixed Garmin snapshot (19 Nov) in `src/app.js`, publicly visible. **Later:** live data (Worker + Garmin + cache) and a readiness note on the Today card (Stef 20 Nov: parked for the future; would implement the Morning HRV check rule with fixed texts, shown only when something is off). Tiles made compact on 20 Nov (Stef: too big, drew too much attention); no snapshot date line.
- **Tomorrow preview** (23 Nov 2026): compact strip at the bottom of the Today card (date, type, title, ★ key, detail), thin left bar in tomorrow's session colour, no macros. Built in `src/app.js` from the plan days, so it crosses into next week on Sundays. Stef preferred it inside the Today card over a separate card.
- **Live recovery data** (22 Nov 2026): the Worker (`worker/index.js`, `wrangler.jsonc` main + assets) serves `/api/recovery`. It logs into Garmin Connect with the mobile-app SSO/OAuth flow (as in the open-source garth library; no official API for individuals), pulls HRV (4 weeks), last night's sleep with real stage levels, and 21 days of resting HR, and caches the result 10 minutes (tokens and data in KV binding `KV` if bound, else per-isolate memory). Secrets in the Cloudflare dashboard: `GARMIN_EMAIL`, `GARMIN_PASSWORD`, `APP_KEY`. The app sends `X-Key`; the key is stored on the device by opening the site once with `?key=...`. Without a key the tiles are hidden, so the public site shows no health data. The service worker never caches `/api/`. Garmin account has no two-step verification (needed for this login). Secrets must be type Secret (plain Text vars are dropped on deploy; `keep_vars` is on as a guard). A branch preview keeps the secrets it was built with, so after changing a secret, the preview needs a new push to pick it up.
- Source plans (14 SWAP PDFs + 2 physio programs) are summarised in `docs/sources.md`. The PDFs and text extracts are in the claude.ai project files under `sources/`, not in this repo (public repo; SWAP plans are paid material and the physio PDFs hold personal details).

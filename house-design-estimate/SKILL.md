---
name: house-design-estimate
description: "Design a house from a brief or a hand sketch into a 2D/3D/walkthrough design page and an editable estimate for any country, using the user's own building codes, currency and local rates (bundled codes and rates are samples only; Vastu optional). Asks for missing site, code and rate details before designing; previews, confirms and applies changes with impact checks. Also audits a plan and makes a designer PDF set."
---

# House design + estimate

Turns a client's brief, a hand sketch or an existing 2D plan into:
1. a **design page** (one HTML file): 2D plan per floor on the left, 3D model on the right with floor isolation and a
   sun simulation for the site, a first-person walk pane below (2D room click flashes the room in 3D and walks you
   into it; E opens doors, O/C all doors, L lights; sun slider runs sunrise to dusk with ▶ Play day, lights come on after
   dusk; layer toggles for plumbing, wiring, exhaust (2D plan, 3D and walk) and X-ray; colour schemes
   (5 presets + pickers for walls, slab, railings, frames, glass, doors, floors); Move furniture: drag, R rotate, Del
   delete, undo, with a live walkway check that outlines in red any piece that cuts the 750 mm way to a door or
   stair; then "Copy my changes" gives JSON for `apply_furn_edits.py`). Controls: Floor (levels + All + roof, show floors
   below) · 3D camera (front from the road, back, sides, top) · straight-on elevations · Sun and shadows (real sun, 21st of each
   month, Play day, sun chart, sunrise/noon/sunset line, lights) · Finishes · Show (furniture, move furniture, room names
   3D, dimensions, Vastu zones, columns and beams, electrical, colour by room type/Vastu zone/daylight, plumbing, exhaust,
   light and air, site 3D with plot wall, gate and road, cutaway with floors spread apart, X-ray, Comments). Cut walls and columns show dark cut faces (cutaway at 4', one floor at 7'). Comments: tick it, click the 2D plan, type a note; pins are numbered per floor, kept in the browser, and "Copy all for chat" gives one list (floor, room, position from the SW corner, text) to paste back into the chat and act on. The 2D plan zooms (wheel, pinch, + / − / Fit) and pans (drag) and shows dimensions:
   opening chain, room chain and overall size on every face, D/W width tags, room clear sizes and furniture sizes, and tabs for rooms, all checks, structure, plumbing/electrical/exhaust, light and air, Vastu, standards
   and the change log;
2. an **estimate page** (one HTML file): the project's currency, every room's lines (qty × rate) taken off the drawing,
   whole-house items, fees and reserves, finish levels, CSV export, user edits saved in the browser;
3. and, for every later change, a **before/after preview** plus an **impact report** that lists what the change
   breaks, what it fixes and which knock-on improvements it opens up.

The workflow rules below come from real design decisions. The bundled **codes and rates are only a sample**: they never
apply to a project by default.

## Toolkit
Scripts, templates, sample data and references live beside this file; paths below are relative to this folder. Needs python3 and, for PNGs, node + Playwright
(`render.js` serves three.js locally when the CDN is blocked).

| Script | Does |
|---|---|
| `scripts/make_all.py design.json OUT [--png]` | design page + estimate + checks + per-floor PNGs |
| `scripts/check_design.py design.json [--md f]` | rule checks: clashes, sizes, light/air, structure, MEP, safety, Vastu |
| `scripts/impact.py old.json new.json [--md f] [--all]` | what changed, new problems, solved problems, knock-on moves, pipe-run and daylight changes, things within 10 ft (floor above/below too), cost delta |
| `scripts/preview.py old.json new.json out.png [--levels ff] [--3d out3d.png] [--title t]` | side-by-side Now/Proposed 2D with changes outlined in orange, optional 3D close-up with walls cut at 5 ft |
| `scripts/apply_change.py design.json proposed.json OUT --tag t --change "..."` | backup → swap in → change log → rebuild all → cost delta |
| `scripts/mep3d.py` (used by build_design) | doors that open/slide, ceiling lights + fans (counts = estimate), switches by the latch side, twin sockets at accessible heights, DB/inverter gear, drains to stacks/gullies/septic, cold/hot water, exhaust fans + ducts to stacks or hood outlets, wiring runs |
| `scripts/apply_furn_edits.py design.json changes.json proposed.json` | turns the page's "Copy my changes" furniture JSON into a proposed design; then Workflow C (impact, preview, confirm, apply) |
| `scripts/paths.py` (used by check_design + the page) | walkway check: a 750 mm clear way (warn) / 500 mm (fail) from the main door or stair to every door and stair, naming the furniture that blocks it |
| `scripts/build_design.py`, `scripts/build_estimate.py ... --compare old_summary.json`, `scripts/render.js` | single steps |

Read `references/schema.md` before writing any design JSON. Other references: `standards.md` (the sample's NBC + NCC/AS numbers),
`vastu.md`, `impact-matrix.md` (change → what to re-check), `estimate.md`, `existing-file-mode.md` (patching a
hand-built file). `examples/sample_house.json` (20' × 60' G+2 with light well) and `examples/sample_40x70.json` (36' × 54' house on a 40' × 70' plot, G+1) are complete houses to copy from.

## Intake gate: ask before designing (every workflow, every country)
Do not zone, draw, write the design JSON or price anything until each item is answered by the user or the user says
"use your default" for it. Read the brief, sketch and project memory first; ask only for what is missing, in **one
message**, with a suggested default beside each question (no default for location, codes or rates: these must be chosen).

1. **Place**: city/state/country, and latitude, longitude, time zone (look these up from the city and confirm).
2. **Plot**: size and shape, road side(s), true north, slope, boundary walls, setbacks and coverage/height limits.
3. **Building codes**: which national, state and municipal codes apply and which edition; any extra best practice wanted
   on top; seismic zone, wind, snow, flood, frost, bushfire/wildfire and termite exposure as relevant; who signs off locally.
4. **Construction system**: RCC frame with brick, loadbearing masonry, timber/steel frame, etc.; local materials and wall thickness.
5. **Rates**: currency, tax basis, and the user's rate book, BOQ or quotes (with date). Or: should you research local rates
   for them to confirm, or use the sample numbers purely as a demo?
6. **Household and rooms**: occupants, storeys, floor height, bedrooms and who uses them, bathrooms, kitchen, parking,
   stair, accessibility, outdoor space, cultural needs (Vastu, puja, prayer room, feng shui, etc. Ask, never assume).
7. **Services**: sewer or septic, mains voltage, gas, solar, battery, data, and:
   - Water source: city supply, well or both. Is the supply daily, and does its pressure reach the roof tank? If yes, no
     underground tank or pump is needed. Is a rainwater tank wanted (separate from any recharge pit)? Settle this before drawing any tank or well.
   - Hot water: solar, heat pump, central geyser or one per bathroom; where the cylinder stands; backup for cloudy weeks.
   - Cooling and heating: which rooms get an AC, and whether other rooms need a future point.
   - Highest known flood level at the plot (it sets the plinth), and what neighbours have built or may build on each side.
   - The user's fitting defaults (see "The user's fitting defaults"): list them and ask for one yes or edits.
8. **Budget and finish level**, units the user reads (feet-inches or metric), language, big appliances with real sizes.

If some answers are still missing, ask again for just those; never fill a gap with a sample
value. Items the user defaults go into the reply as an "Assumptions" list and into project memory. The scripts enforce the core of
this: `make_all.py`, `build_design.py`, `build_estimate.py` and `apply_change.py` stop and print the open questions when
`project.location/north_deg/road/plot/boundary/occupants/codes`, `estimate.rates` or `vastu.enabled` is not set.
Never write a placeholder into the JSON just to get past the gate.

## Country setup: codes and rates
- **Codes**: copy `data/codes_template.json` to `codes_<country or state>.json` beside the design and set `project.codes` to it. Fill each
  limit from the code text, edition and clause the user supplies, or that you find in an official source and the user
  confirms; put the clause in `refs`. Leave unknowns `null`: that check is skipped and the report says NOT CHECKED.
  Never borrow another country's number. Show the filled table to the user before the first build, and say that
  local licensed professionals must verify it. `"codes": "sample"` (a mixed demo set) is only for
  demos, or a project whose user confirms those codes.
- **Rates**: copy `data/rates_template.json` to `rates_<place>_<year>.json`, set `estimate.rates` to it, set the currency and fill in prices
  with their quote or source. `0` = not applicable; `null` = unknown, and the estimate stops and lists what it needs.
  Never convert the sample rates by exchange rate. `"rates": "sample"` needs the user's explicit OK; the page is then
  labelled SAMPLE RATES, and you say so every time you quote a total.
- **Structure**: openings only fit walls up to 13.5" thick; the column, beam and slab checks are for RCC frames. For
  other systems leave `structure.columns` empty and those limits `null`, and tell the user structure is not checked.
- **Units**: the JSON is in inches and the pages show feet-inches and sq ft (some checks in metric). Convert for metric users in chat
  and say that the pages are still in feet. Enter rates per sq ft / running ft (per m² ÷ 10.764, per m ÷ 3.281).

## The user's fitting defaults
These are the user's own standing choices from an earlier house. State them in the intake message and confirm them once per
project. Local code wins where it is stricter. They replace the sample's values.

**Electrical**
- "1 socket" always means one twin (paired) socket. Bedrooms: exactly one twin on each side of the bed head, no extras.
- Sockets are 16 A on wire rated for 20 A. ACs and an induction hob keep their own 20 A or larger circuits.
- One switch runs all the lights of a room, never one switch per light. Two-way only where it earns its place: a room with two entrances
  (lights and fan), a bedroom between its door and the bedside (not the balcony), and each stair flight.
- Bathrooms: one switch for lights, a separate one for the exhaust.
- Separate MCBs for lights, sockets and kitchen on every floor. No circuit is shared between floors, except the stair two-way,
  which is fed from the floor where it starts.
- All wiring and pipes concealed. Show the electrical plan before changing it.
- Bedrooms have two ceiling lights, one each side of the fan, both on the room's one switch (24 W, 3000 K each in a normal bedroom).
- Every light has a wattage and a colour on the plan: 4000 K in kitchen, bathrooms, storage and wardrobe, 3000 K elsewhere. See "Light and sun".

**Plumbing and wet rooms**
- A bidet at every WC. Bathroom and toilet walls fully tiled.
- Every pipe box has a hinged access door on every floor, floor to ceiling, with shut-off valves or a cleaning plug behind it. Make it two doors, one
  above the other, split at about 7'-0" with a rail and a handle each, so no board is over 8 ft. In a wet room stand it on a 3" tiled kerb.
  No counter, sofa or shelf in front of it.
- Exhaust ducts end outside, at a roof cowl or wall vent.

**Openings**
- Every external sliding window or door gets an insect-net leaf on its own track. Opening the glass must never move the net across the way.
- Wardrobes run to the ceiling, and are priced at that height.
- Doors to a terrace or sunroom are flush, with no small step to trip on. See "Rain at flat roofs and flush doors".

## Golden rules (the client's standing preferences)
1. **Never put prices on the design page.** Costs go only in the estimate file (and in chat when the user asks).
2. **Never change the design or estimate files until the user confirms.** First restate your understanding of the
   request plus any problems you see (headroom, structure, Vastu, cost), then propose.
3. **Always show a 2D preview image before applying** (`preview.py`), a 3D close-up when it helps. Save previews under
   the project's `previews/` folder and attach them.
4. **Back up before every change** (`apply_change.py` does it: `backups/<file>_pre-<tag>.*`).
5. **After every change, chase the knock-ons**: run `impact.py`, then walk `references/impact-matrix.md` by eye for
   plumbing, electrical, exhaust, structure, light/air, Vastu, furniture clashes and the floors above and below.
   Offer the improvements the change makes possible as options. Example: moving the front-west pipe
   box to the stair side to take noise out of the living room also put it right beside the master ensuite's
   north-west corner, so the shower could move north into that corner — shorter drain, wet zone away from the door.
6. **On apply, update everything** (plan, estimate and, once it exists, the designer PDF, in the same step; see "One source of
   truth"): estimate (quote old → new total), design page, walkthrough, page texts and notes
   that described the old state, change log, and project memory.
7. Each decision the user makes stays made: do not re-propose an option they declined (keep a "declined" list in memory).
8. Follow the **project's own codes** (`project.codes`) plus any best practice the user asked for, adapted to local materials
   and trades. Cite only those codes. Concept stage only: say that structure, MEP sizing and approval need locally licensed
   professionals. NBC and AS/NZS numbers in this skill belong to the sample.

## Cross-service clash check (before the user sees any plan)
`check_design.py` covers rooms, fixtures, doors and pipe boxes, but not most clashes between services and structure. Run the script in
"Automatic checks for past mistakes" first: it does the pillar, pipe, duct, plate and window items below. Do the rest by coordinates, on every floor, for a new plan and after every change, and report each as pass, fail or not checked:
1. **Pillar against openings**: no pillar inside a door, window or walkway; every door keeps its full clear width.
2. **Pipes and ducts against pillars and beams**: no drain, riser, supply pipe, duct or cable runs through one. Check the duct's
   height against the beam's underside, the kitchen hood above all.
3. **WC, basin and shower against pipe box and pillar**: use the box's outer size, not only its centre.
4. **Switches, sockets and boards**: none in a door opening, across a window, in open space or behind furniture. A plate on a pillar
   needs its box cast into the concrete, so list it. Boards stay out of the rain.
5. **False ceiling depth**: the drop holds the pipes, their fall and the ducts, with clear height still legal under it and under deep beams.
6. **Shelves, cabinets and screens against windows**; outdoor AC units and gas cage against windows and the plot line.
7. **Stacks and risers** line up on every floor and run on to their roof vent or cowl.
8. **One position per item**: each tank, pump, meter and pit is drawn in the same place on every sheet and view.
9. **Rain**: every flat roof, terrace and light well has an outlet and an overflow, and no pipe is left serving something that was removed.
10. **3D and walkthrough**: nothing floats, stretches or blocks a stair, and every room can be reached.

Fix failures in the proposal before showing it. Pillar and beam sizes remain starting sizes for the engineer.

## Automatic checks for past mistakes
Run after `check_design.py` on every new design, every proposal and every applied change. Save the script once per session, then run it:

    awk '/^```python house_checks/{f=1;next} /^```/{f=0} f' SKILL_DIR/SKILL.md > house_checks.py
    python3 house_checks.py SKILL_DIR design.json [design_page.html ...]

- **FAIL**: fix it in the design, or tell the user why it stays. Never show a plan with an unexplained FAIL. **WARN**: look at it once.
- If the script cannot run, say "not checked". That is never a pass.
- `bed-sockets` counts the automatic general sockets too: set the room's `elec.S` to 0, or move the bed.
- When the user removes something, add it to `project.removed` in the design JSON as `["search words", "what and when"]`. The script then finds
  old notes that still describe it. Search the estimate lines for the same words by hand.
- **When a new mistake turns up**: put it back into a copy of the design, prove the script misses it, add a check until it is caught, keep the
  improved script in the project folder, use that copy from then on, and offer the user the same change to this skill.
- For a hand-built page that has no design JSON, write a small reader that gives the same data (openings, pillars, beams, pipes, plates) from the page
  and its 3D scene, and apply the same rules.
- The bundled sample houses fail these checks (pillars inside doors, for example). Copy their JSON pattern, never their positions.
- `low-headroom` measures from every tread and landing to the beams, pipes, floors and flights above, ignoring the outer 5" at the walls. It asks for
  6'-8": if the project's code asks for more, change the 80 in the script. `plate-on-pillar` is a list for the builder, not a fault.
- Not covered: whether a pipe-box door can open, overflows, false-ceiling depth, bidets, code numbers, looks. Those stay on the list above and in the audits.

```python house_checks
import sys, re, json, copy
skill, path, pages = sys.argv[1], sys.argv[2], sys.argv[3:]
sys.path.insert(0, skill + '/scripts'); import hdlib, mep3d
d = hdlib.load(path); S = d['structure']; M = mep3d.extras3d(copy.deepcopy(d))['boxes']; out = []
F = lambda sev, rule, msg: out.append(f"{sev} {rule}: {msg}")
ft = lambda v: f"{int(round(v)//12)}'-{round(v) % 12}\""
at = lambda b: f"{ft((b[0]+b[3])/2)} from west, {ft((b[1]+b[4])/2)} from south"
hit = lambda a, b, t=.5: all(min(a[i+3], b[i+3]) - max(a[i], b[i]) > t for i in range(3))   # boxes: x0 y0 z0 x1 y1 z1, inches
rect = lambda r, z0, z1: [r[0], r[1], z0, r[0]+r[2], r[1]+r[3], z1]
WET = dict(plumb='drain', cold='cold pipe', hot='hot pipe', exh='exhaust duct', rwp='rain pipe'); pipes = [(WET[b['k']], rect((b['x'], b['y'], b['w'], b['d']), b['z'], b['z']+b['h'])) for b in M if b['k'] in WET and b['z'] > d['levels'][0]['ffl']]
TALL = {'wardrobe', 'fridge', 'cupboard', 'shelf'}; LOOSE = {'geyser', 'ac', 'mirror', 'skylight', 'solar', 'rug', 'sofa', 'plant', 'chair', 'desk'}
for l in d['levels']:
    z, H, n, cw, cd = l['ffl'], l['h'], l['name'], *S['col']
    pil = [(f"C{i+1}", [c[0]-cw/2, c[1]-cd/2, z, c[0]+cw/2, c[1]+cd/2, z+H]) for i, c in enumerate(S['columns']) if len(c) < 3 or l['id'] in c[2]]
    beams = [] if l.get('roof_level') else [(f"at {ft(r[0])}, {ft(r[1])}", rect(r, z+H-S['beam'][1], z+H)) for r in hdlib.beams_for(d, l)]
    ops = [(k, o, rect(r, z + (o.get('sill', 36) if k == 'window' else 0), z + o.get('head' if k == 'window' else 'h', 84))) for k in ('door', 'window') for o in l[k+'s'] for r in [hdlib.opening_rect(o, d, l)] if r]
    near = lambda o, b, g: [b[0], b[1]-g, b[2], b[3], b[4]+g, b[5]] if o['o'] == 'h' else [b[0]-g, b[1], b[2], b[3]+g, b[4], b[5]]
    plates = [(b['what'], b['x']+b['w']/2, b['y']+b['d']/2, b['z']+b['h']/2) for b in M if b['lv'] == l['id'] and re.search('socket|switch', b.get('what', ''))]
    for k, o, b in ops:
        for i, p in pil:
            if hit(b, p): F('FAIL', 'pillar-in-opening', f"{n}: pillar {i} stands inside {k} {o['id']} at {at(b)}")
        for q, x, y, h in plates:
            if hit([x-1.5, y-1.5, h-2, x+1.5, y+1.5, h+2], near(o, b, 6), 1.2): F('FAIL', 'plate-in-opening', f"{n}: {q} sits in {k} {o['id']}")
        for q, p in pipes:
            if hit(p, b, .3): F('FAIL', 'pipe-across-opening', f"{n}: {q} crosses {k} {o['id']}")
    for q, p in pipes:
        for w, L in (('pillar', pil), ('beam', beams)):
            for i, c in L:
                if (w == 'pillar' or min(p[3]-p[0], p[4]-p[1], p[5]-p[2]) > 1.7) and hit(p, c, .8): F('FAIL', f'pipe-through-{w}', f"{n}: {q} runs through {w} {i}, {ft(p[2]-z)} above the floor")
    for q, x, y, h in plates:
        for i, p in pil:
            if p[0]-2 < x < p[3]+2 and p[1]-2 < y < p[4]+2: F('WARN', 'plate-on-pillar', f"{n}: {q} at {ft(x)} from west, {ft(y)} from south is on pillar {i}: its box is cast into the concrete, so list it")
    def steps(v, base):   # every tread and landing: name, plan rectangle, height of its top, thickness below
        for fl in v.get('flights', []):
            a, c, w, dp = fl['r']; N = fl['n']; k = fl['dir']; t = (dp if k in 'NS' else w) / N
            for s in range(N):
                o = (s if k in 'NE' else N-1-s) * t
                yield f"step {s+1} going {k}", ([a, c+o, w, t] if k in 'NS' else [a+o, c, t, dp]), base + fl.get('z', 0) + (s+1)*v['rise'], v['rise']+6
        for g in v.get('landings', []): yield 'landing', g['r'], base + g['z'], 6
    up = next((u for u in d['levels'] if u['ffl'] == z+H), None)
    over = [(f"beam {i}", c) for i, c in beams] + [(q, p) for q, p in pipes]
    if up: over += [(f"the floor of {q['n']}", rect(q['r'], z+H-6, z+H)) for q in up['rooms'] if q.get('k', 'room') not in ('stair', 'void', 'court', 'yard')]
    for u in (l, up) if up else (l,): over += [('the flight above', rect(r, t-th, t)) for v in u['stairs'] for _, r, t, th in steps(v, u['ffl'])]
    for v in l['stairs']:
        low = {}
        for nm, r, t, _ in steps(v, z):
            for q, c in over:
                gap = c[2] - t
                ix, iy = (5, 5) if nm == 'landing' else (5, .6) if nm[-1] in 'NS' else (.6, 5)
                if 12 < gap < 80 and hit([r[0]+ix, r[1]+iy, t, r[0]+r[2]-ix, r[1]+r[3]-iy, t+80], c): low[q] = min(low.get(q, (99, '')), (gap, nm))
        for q, (gap, nm) in low.items(): F('FAIL', 'low-headroom', f"{n}: {ft(gap)} clear above {nm} of {v['id']}, under {q} (6'-8\" needed, or the local code)")
    for x in l['fixtures']:
        b = rect(x['r'], z, z+36); r = x['r']
        if x['t'] not in LOOSE:
            for i, p in pil:
                if hit(b, p, 2): F('WARN', 'fixture-in-pillar', f"{n}: {x['t']} {x['id']} runs into pillar {i}")
        for k, o, w in ops:
            if x['t'] in TALL and k == 'window' and hit(rect(r, z, z+x.get('h', 84)), near(o, w, 4), 2): F('FAIL', 'furniture-over-window', f"{n}: {x['t']} {x['id']} covers window {o['id']}")
        if x['t'] == 'bed':
            rm = next((q['r'] for q in l['rooms'] if q['r'][0] <= r[0]+5 <= q['r'][0]+q['r'][2] and q['r'][1] <= r[1]+5 <= q['r'][1]+q['r'][3]), r)
            g = dict(W=r[0]-rm[0], S=r[1]-rm[1], E=rm[0]+rm[2]-r[0]-r[2], N=rm[1]+rm[3]-r[1]-r[3]); hd = x.get('head') or min(g, key=g.get)
            side = [(px-r[0]-r[2]/2) if hd in 'NS' else (py-r[1]-r[3]/2) for q, px, py, _ in plates if 'socket' in q and r[0]-26 <= px <= r[0]+r[2]+26 and r[1]-26 <= py <= r[1]+r[3]+26 and abs(dict(N=r[1]+r[3]-py, S=r[1]-py, E=r[0]+r[2]-px, W=r[0]-px)[hd]) < 24]
            c = (sum(v < 0 for v in side), sum(v > 0 for v in side))
            if c != (1, 1): F('FAIL', 'bed-sockets', f"{n}: {x['id']} has {c[0]} + {c[1]} twin sockets at its head, the rule is 1 + 1")
MONEY = r'\bRs\.? ?\d|₹|(?i:\b(lakh|crore|rupees?|costs?|prices?|priced|quotation)\b)'
for name, t in [(f"note of {r['id']}", r.get('note', '')) for l in d['levels'] for r in l['rooms']] + [(p, open(p).read()) for p in pages]:
    t = re.sub(r'(?s)<script.*?</script>|<style.*?</style>|<[^>]+>', ' ', t)
    for m in re.finditer(MONEY, t): F('FAIL', 'money-word', f"{name}: ...{t[max(0, m.start()-40):m.end()+30]}...")
    for w, why in d['project'].get('removed', []):
        for m in re.finditer(w, t, re.I):
            c = t[max(0, m.start()-50):m.end()+50]
            if not re.search(r'(?i)\b(no|not|removed|instead|replace[sd]?|without)\b', c): F('WARN', 'old-note', f"{name}: ...{c}... ({why})")
out = sorted(set(out)); print('\n'.join(out) or 'No past mistake found'); sys.exit(any(o[0] == 'F' for o in out))
```

## Light and sun
- **Direct sun**: before saying that sun reaches a courtyard, light well or room, trace the real sun path for the site by month and hour through the
  3D model, with the walls and floors above in place. Report the months, the hours and the share of floor lit. "Bright" and "in the sun" are different answers.
- **Daylight**: state what the figure assumes (wall and floor colours, dirty glass, nets, grills, inner doors shut, neighbours built or not). Use the
  finishes actually specified: a white floor and white paint can raise a dark room's figure a lot.
- **Brightening a dark room**: test each idea alone in the simulation and rank by gain, including "change nothing and use lights". Say which ideas are
  too weak to pay for. Usual candidates: lighter finishes, larger glass, walk-on glass floor, open-grating stair treads above glass, light pipes, moving a wall.
- **Sun mirrors in a light well** need an angle per month. Find it by simulation, check that the beam lands on the floor and not on a wall, and
  give a month-by-month table. One fixed angle rarely works all year.
- **On the page**: a room that is dark at that hour is shown dark. Lights start off, with a switch for each room, and sunny, cloudy and foggy skies if wanted.
- After any change to walls, windows, doors, glass, grills, floor height or roof, run the simulation again and replace every old figure.
  If it was not run again, say so. Pictures for the PDF use even studio light.
- **Electric light**: lux is about watts x 100 lm/W x 0.4 / floor area in m2 for LED ceiling lights. Give one table of all lights (room, watts, colour, lux) and
  a buying list, and say that a lighting designer has not checked it.

## Rain at flat roofs and flush doors
- Lead terrace water to an existing rain pipe first, before adding a new stack or box. Check that the route cuts no beam, falls all the way
  (about 1:100) and drops nothing over the rooms below. Check the pipe size against the local rain intensity.
- A flush door needs a floor-level channel drain with a grate across the whole opening. Say where the water goes if the outlet blocks, and keep a
  step or kerb at the door that protects the house itself.
- Glass or polycarbonate around a stair or terrace stands on a low upstand (about 1 ft), not on the wet floor.
- Railings: ask "full height or guard height?" for each upstairs opening. Removing a pane that acted as the guard means a new guard.
- Walk-on glass and its slab opening, and any glass under a stair, go on the engineer's list.

## Subagent team
Every workflow runs through four subagents, using the prompts in `references/agents/`. Spawn each as a general-purpose
agent (researcher and reviewer may use Explore): give it that file's full text, the absolute path of this skill folder, the project folder,
the file names and everything it needs from the chat, since it sees nothing else. Run independent lookups as parallel researchers.

| Role | Prompt | Used in |
|---|---|---|
| Researcher | `researcher.md` | A1 and B4 (lat/long, code clauses, hazards, rates if asked) |
| Architect | `architect.md` | A2, C1 (zoning, grid, cores, room schedule, knock-ons) |
| Builder | `builder.md` | A3–A4, A6, B3, C2–C3, C5 (JSON, checks, renders, previews, apply) |
| Reviewer | `reviewer.md` | after every builder step, before anything goes to the user |

The main session keeps everything that touches the user: the intake gate, reading the sketch, restating requests,
every confirmation, replies and project memory. Subagents never ask the user anything; when one reports an open
question or a "not found", the main session asks the user. Loop builder → reviewer for must-fix issues up to 2
rounds, then show the user what is left. Show the user only the reviewed results, and do not paste raw agent reports.

## Workflow A: new design from a typed brief
1. **Intake gate** (above): pull what you can from the brief, ask for everything missing in one message, then **stop and
   wait**. Do not start step 2 until the answers are in. Then do the country setup and have the user confirm it.
2. **Zoning first.** Decide bands and grids before rooms: structural grid (spans within the code's limit, columns lined up on every
   floor), one or two wet cores stacked floor over floor with stacks in pipe boxes beside pillars and away from
   bedroom/living walls, stair position and turn, light well / courtyard where the plan is deep. Only if the user wants Vastu: light well centre or NE,
   kitchen SE or NW, master SW, puja NE, toilets W/NW. Orient for the site's hemisphere and climate. A 20'-wide terrace house needs a light well; a deep plan needs cross-ventilation
   north–south.
3. **Write the design JSON** (copy `examples/sample_house.json`): rooms as brick-to-brick rects with wall gaps, every
   door and window, fixtures and furniture at real sizes, stairs with risers that add up, columns, stacks, exhaust
   routes, electrical gear, water/solar/septic. Copy the geometry pattern only: replace the sample's location, `codes`, `rates`,
   `vastu` and `seismic` with the user's answers.
4. **Self-check loop (repeat until clean)**: `check_design.py`, then `house_checks.py` (above) → fix every **fail**; fix or justify every **warn**;
   render the PNGs and LOOK at each floor (labels inside rooms, doors swing the sensible way, nothing floating,
   walls where you expect, stair arrives where the hall is); compare each wet room with what is above and below;
   sanity-check the estimate against a local cost per area from the user or a cited local source (not the sample rates).
5. **Show the 2D plans** (all floors in one message) with a short "how it works" and the open compromises. Wait for
   the user's yes or edits before building the full page.
6. **Build** with `make_all.py`, check the page loads without errors (`render.js` prints PAGEERROR), screenshot the 3D
   once, then deliver both HTML files plus the floor PNGs.

7. When the layout settles, offer the three audits (Workflow D), then the designer PDF (Workflow E).

## Workflow D: three audits before final files
Run them on the settled plan, before structural drawings or the designer PDF. They change nothing: each finding gets a number,
location, reason, fix and rough cost.
1. **Codes, structure, climate and cost**: setbacks, height, coverage, floor area ratio, side-wall openings, light well size; spans, torsion, pillar
   sizes; drainage, flood, summer heat, winter sun; stale or oversized estimate lines.
2. **Services and a year of living**: water, hot water, drains, vents, exhaust, breakers, backup power, outages, cleaning and repair access, alarms.
3. **Layout and daily use**: walkways, kitchen work, bathroom use, storage, laundry, furniture at real size, elderly access.

When the user asks for savings, add a **savings review** of the estimate, in this order:
1. **Counted twice**: a set rate that already includes an extra line (window with net and slider, stair with railing, vanity with basin), floor finish
   priced over a stairwell or void, and doors that also sit in a glass line. The house does not change.
2. **Priced too low**: height, size or model smaller than drawn. Report these with the savings, never after them.
3. **Same rooms, simpler specification**, then **changes to the look**, then **savings that need the engineer** (floor height, beam sizes, footings), then
   **build later**, which moves spending and does not remove it.

Give each its amount with fees included, what the user gives up, and what the figure rests on (quote, own rate, assumption). When a saving drops a
safety or code item, such as a hot-water mixing valve, say the consequence plainly before building it.

Merge the results into one list, most serious first. Say which code texts could not be opened and who must confirm them.
Build only the numbers the user picks, through Workflow C. Record declined items and do not offer them again.

## Workflow E: designer PDF set
Goal: a designer who has only the PDF can redraw the whole house.
1. **No costs**, no private names, and the project's own title on every sheet. Search the PDF text for currency and price words before sending.
2. **Sheets**: site; for each floor, architecture with dimensions, furniture, structure, lighting and switching, sockets and breakers,
   cold and hot water, drainage, exhaust; roof; section; elevations; stairs; 3D views.
3. **Tables**: room by room, every door, window, fixture, socket, switch, light, pipe, duct and finish, with size, height and
   position from one fixed corner of the building.
4. **Open points sheet**: each unsettled item, a suggested answer and who confirms it (user, architect, engineer, electrician or municipality).
5. **Rebuild test**: recreate the plan from the PDF's tables alone and compare it item by item with the live plan. Include ducts, vents, cowls and
   the roof. Report matches out of total, and name anything the comparison does not cover.
6. Where the PDF and plan differ, say which is right, and ask to correct the other so only one version exists.
7. The PDF does not follow later plan changes by itself: rebuild and retest it after each one. Tell the user which file replaces which.

## One source of truth
- One design file drives the plan, 3D, PDF and estimate. Keep one current version of each and label older ones as old.
- After every change, search all page text, room notes, tables and code comments for words that describe the old state.
- **Drawn against priced**: every drawn item has an estimate line, and every line has a drawn item or is a named whole-house item. List
  what is priced but not drawn, drawn but not priced, or priced at another size than drawn (pillars, doors, tanks).
- Label assumed rates in the file and in the reply. Keep optional extras out of the core total.
- When a decision is reversed, remove every trace from plan, PDF and estimate, and mark the old memory note as replaced.
- Avoid stacking patches on a finished page. Change the source and rebuild, and remove code that is no longer used (next section).

**Changes that spread further than they look**
- **Floor height**: levels, stair risers and headroom, roof stair, window heads, wardrobe and pipe-box door heights, wall areas, pipe lengths, clear height
  under deep beams, daylight, section drawing and page text.
- **A pillar added or removed**: size the beams on that line again, both ways. A deep beam may no longer be needed.
- **Beam depth** is one number, slab included, in the structure table, 3D, PDF and estimate.
- **Furniture moved**: its sockets and lights do not follow by themselves, and it may now block a pipe-box door.

## Keep the design page fast and simple
For any page that grows beyond what `make_all.py` builds, or a hand-built page that keeps getting changes.

**Source**
- Never edit the finished HTML by hand. Build it with one command from a source folder: one house data file, then separate files for the 2D plan, 3D,
  services, walkthrough, page text and style.
- Keep a one-page code guide there: which file holds what, how to build and test, and what other scripts read from the page.
- Use one coordinate system everywhere (inches from the south-west corner). If a mapping is unavoidable, keep it in one file and document it.
- Take text, tables, section and site drawings from the house data where possible. List in the guide whatever is fixed text and must be
  updated by hand.
- A new plan option gets its own data file. When the user picks one, remove the other options' code from the live page and keep a backup.

**Speed**
- Draw a 3D frame only when something moved or changed. Fans and the walkthrough keep drawing only while they are visible.
- Update shadows only when the sun or the model changes.
- Share materials and merge pieces that use the same one. Never create a material per piece.

**Phone**
- One finger up or down scrolls the page, sideways moves the view, two fingers move and zoom, in the 2D, 3D and walk panes. Never set
  `touch-action: none` on a whole pane: the page gets stuck. Test with touch, and say if it was only an emulated phone.

**Clean-up without changing the house**
1. Back up the page. Record every floor, tab, tick, button and 3D view of the old page, plus its list of check findings.
2. Restructure, then compare the new page with that record. List every difference, however small, and tell the user which ones remain.
3. The check findings must be the same as before. Do not fix design problems in the same step: report them separately.
4. Measure file size, loading time and idle processor use before and after, and quote both.
5. Test the mouse, comments, saved settings and walkthrough. Do not use `alert`, `confirm` or `prompt`: some app views block them, so use a second tap.
6. Update every script that reads the page (PDF, checks), and mark the old source folder as no longer used.

## Workflow B: from a hand sketch or an existing 2D plan
1. Read the image carefully (zoom/crop if needed). Write down every number you can read, which walls are outer, the
   scale (from a written dimension, door widths ≈ 3'-0", or a known plot size), where north and the road are.
2. List what is unclear (illegible numbers, rooms that do not add up to the plot, missing stairs/windows) and your
   assumption for each.
3. Transcribe into a design JSON, render the 2D, and send it **next to the sketch** with: "This is how I read your
   sketch — please check sizes and positions", plus the assumptions and the check results that matter (e.g. stair too
   steep, room under minimum, WC over the kitchen). Do not "improve" the layout silently: offer improvements separately.
4. Ask the intake-gate questions the sketch does not answer in that same message. After the user confirms the reading **and**
   answers them, continue with Workflow A steps 4–6.

## Workflow C: a change request
1. Restate the request in one or two sentences and name any problem with it (headroom, span, Vastu, a fixture it
   displaces). If it can be read two ways, say which reading you chose.
2. Copy the JSON to `proposed.json`, make the change (append new items at the end of lists so auto ids stay stable).
3. `impact.py current.json proposed.json --md impact.md`, `house_checks.py` on proposed.json, and `preview.py ... --3d ...`. If the change creates new
   fails, fix them in the proposal or present them as a choice.
4. Send: the preview image(s), what changes, new problems + your fix, problems solved, **knock-on improvements now
   possible** (as options), cost delta. Then stop and wait.
5. On "apply" (or a pick on a decision card): `apply_change.py ... --tag <short-tag> --change "..." --impacts "..."`,
   confirm the page loads, send the applied picture and the new estimate total in one short message.
6. If the user picks a knock-on improvement, that is a new change: preview it the same way unless they said "just do it".

## What a complete design covers (use as the review list)
Use what fits the project; standards and fittings named here come from the sample code set, so swap in the local ones.
Structure grid and column sizes, seismic notes, boundary footings · room sizes on finished faces, heights, stair
(rise/going/headroom/turn) · wet cores stacked, sunken slabs for level-entry showers, AS 3740 waterproofing, drain
runs and vents, exhaust routes to roof cowls, rainwater pipes hidden in pipe boxes with overflow scuppers · service
room for meter/DB/RCDs/SPD/inverter/battery/network cabinet, riser, RCD on every circuit, smoke alarms, sockets at
accessible heights · solar PV + hybrid inverter, solar hot water, roof tanks (underground tank and pump only if the supply cannot reach them), rainwater harvesting if wanted,
septic + soak pit · light well / skylight with louvres, cross-ventilation, sun study (shading, chajjas), window
standard (e.g. W1 = fanlight + fixed + sliding, fixed mesh), 125 mm restrictors upstairs · furniture and appliances at
real sizes with clear spaces and 750 mm walkways to every door and stair (never block a path), wardrobes and joinery · Vastu check with remedies · LHD step-free entry, outward/sliding
WC door, Grade A glass · CCTV, Wi-Fi APs per floor, Cat6 riser · LPG cage outside with copper line · dust control,
finishes, termite barrier · estimate per room with whole-house items and reserves.

Lessons learned (check every design, adapted to local practice): beams shown on the 2D plan between columns · switches inside wet rooms at the
latch side, mirror socket beside each basin · one twin socket each side of the bed head, two-way switching between bedroom door and bedside · PIR
sensors on halls, passages and stairs, two-way/three-way switching along paths · twin 16 A sockets on 20 A wire · utility meter on the GF
road-side face · RW pipes = max(2, roof m²/80), hidden in pipe boxes with scuppers · stacks never on a living or bedroom
wall (move the shower instead) · use the space under the first stair flight · sliding wardrobe doors where a swing
would block the walkway. · every wall between two rooms is really there in 2D and 3D: an opening only cuts the wall
it runs along (checks wall-missing and opening-cuts-wall fail otherwise); every lit room has its light + fan switch INSIDE at
the door you enter by (latch side, 1.1 m; check switch-entry), with the bedroom two-way at the bedside as its second point, a second hall door
gets a two-way, ensuite/wardrobe doors don't · look at each floor in 2D and 3D before
sending, and compare against the client's drawing room by room when converting an existing plan.

## Replies
Lead with the result or the decision needed. Short sentences, key numbers in bold, the project's currency and number format
(e.g. 1,234,567 or 12,34,567), feet-inches or metric as the user prefers. Times in the user's
local time. One proposal per message; put long lists in the attached report, not the chat.

## Project memory
Save what a later session must not re-ask: chosen plan and file names, site facts (location, north, boundary walls), codes file and edition, rate book, date and currency,
appliances, the user's preferences, every applied change with its tag, backup and estimate total, and options the
user declined. One topic file per subject.
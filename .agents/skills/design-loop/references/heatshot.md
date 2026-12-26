# Heatshot: how the instrument behaves

A description of the Heatshot MCP tools and what their numbers mean. Tool names are given bare; depending on your
agent host they may be prefixed with your Heatshot server name.

## Two readings of one design

Heatshot reads a design at two scales, and they answer different questions.

| Reading | Tools | What it answers |
|---|---|---|
| **One screen** | `analyze_image`, `analyze_url` (with `over_time`) | where the eye lands first on this screen, second, third; what is seen within 1 s and 3 s; when each element is first looked at and how long it holds the eyes; contrast, text load, clarity, empirical Design Creativity (`0.0-10.0`), findings |
| **The whole visit** | `simulate_visit` | what a panel of simulated visitors does on the whole page: how far they scroll, what they read and what they only scan, when each key element is first seen, whether they find what they came for and when they give up, where they leave; on desktop and on a phone |

One screen is what a viewer sees at once. A long page is never read as one tall picture: the screen reading takes the
page screen by screen, the visit reading takes the page as a visit.

## One screen

| It gives | Meaning |
|---|---|
| Attention areas in viewing order | where the eye lands first, second, third; each with its share of attention and the chance it is seen in 1 s |
| Share of attention per element | how much of all looking falls inside the element's box |
| Seen within 1 s / 3 s | the chance a viewer has looked at it by then |
| Verdict per named element | needs work / typical / strong, against elements of the same class and size on selected best designs in the category |
| Focus 0-100 | how concentrated attention is: scattered below 25, focused from 75 |
| Clarity, cognitive load | how easy the screen is to take in at a glance |
| Design creativity (`0.0-10.0`) | calibrated originality and visual craft (`score`, `visual_score`, `band`, `srd`, `archetype_target_band`, `percentile_in_category`, `compared_with` `"selected designs in category"`, `mode` `"visual"` or `"visual+live"`, `live_bonus`, four sub-dimensions `layout_originality`, `visual_craft_richness`, `typographic_expression`, `interactive_depth`, and diagnostic cues) |
| Text | words on the screen, words read at first glance and their reading time, lines below their contrast target |
| Findings | checks that did not pass, each with "needs X (now Y)" |
| Heat map | the same prediction as a picture over the design |

### Over time (`over_time`)

`analyze_image` and `analyze_url` take `over_time: true` (or `{horizons_s, spans_s, onsets}`). Each screen then also
gives, per element: when it is first looked at (`time_to_first_look_s`), how long it holds the eyes (`dwell_s`), the
share of people who have seen it by each second (`seen_by`) and, for text, read it (`read_by`), and its share of
attention by phase. The default horizons are 1, 3, 5 and 10 s. The reading is validated to 7 s; a horizon past 7 s is
extrapolated (it holds the settled map), and the answer marks it. `spans_s` asks for attention over chosen spans of
time; `onsets` says what appears on the screen after it opens and when (a panel sliding in, a banner after two
seconds), so the reading follows the screen as it changes.

## The whole visit (`simulate_visit`)

`simulate_visit` runs a panel of simulated visitors through the page and reports, per viewport (desktop 1440x900,
mobile 390x844, both by default):

| It gives | Meaning |
|---|---|
| Time on page | how long the visit lasts, as quantiles, and the share cut by `max_seconds` |
| Scroll depth, reach by screen | the share of visitors who reach each screen of the page |
| Reading | the share of the page's text read and the time spent reading (`read_share`, `reading_s`), and the reading spans: which blocks are read and which are only scanned |
| Key elements | for each element named in `priorities`: the share who see it, when it is first seen, the share who read it |
| Goal | with `goal`: the share who find it before leaving, time to find, the share who leave without finding it (give-up), and when and how deep they give up |
| Where people leave | the screens where visits end |
| First-screen creativity | per-viewport Design Creativity (`0.0-10.0` with `srd`, band, and target band) on desktop and mobile |
| Visit strip | one picture per viewport: the page as a strip of its screens with the simulated visit drawn over it; read it yourself beside the numbers |

Every headline number carries its smallest real difference (`srd`, shown as ±): two versions whose numbers differ by
less than it are not told apart. A number reaching past the validated horizon is marked extrapolated in its note.

The visitors:

- `preset`: `bouncer`, `scanner`, `reader` or `explorer`; omitted, the usual mix of people. `dials` (`interest`,
  `reading`, 0-100 percentiles) instead of a preset; never both.
- `goal`: what the visitor came for, as its visible text or a locator object (`text`, `id`, `selector`, `box`,
  `box_css` + `viewport`, `label`). `found_when` says when it counts as found: `seen` (the default), `evidence` (read
  or looked at long enough) or `clicked`. `goal_form` picks the goal model (`goal-p2` the default, `goal-p1`, `goal-p3`).
- `page_type` calibrates the visitors to the kind of page (`auto` the default, `landing`, `product`, `article`,
  `docs`, `app`, `search`, `social`, `video`, `mixed`, `unknown`). `auto` reads the kind from the page's address; for a
  local survey, from the path the capture walked (`page_path` in the bundle). Give `page_type` when that path names no
  kind of page: a local file, a path such as `/v2/x`, a hashed route.
- `panel`: 100, 200 (the default) or 500 visitors. A bigger panel narrows the margin. Versions compared are simulated
  at the same panel.
- `max_seconds`: the longest visit, 10-300 (default 300).
- `renders`: `strip` (the default, one visit strip per viewport) or `none`. `detail`: `concise` (the default) or
  `detailed` (per element and per reading block).

The page comes in one of three ways, exactly one per call:

| Input | When |
|---|---|
| `url` | a live public page; the first call captures it (a `job_id` to poll with `get_job` when it runs in the background), later calls within 24 hours reuse the capture; `fresh: true` captures it again after the page changed |
| `local_survey_upload_id` | a page on localhost, a private network or behind a sign-in, captured where it runs (below) |
| `survey_id` | a page already captured (`srv_…`, from either of the above), kept 24 hours: another preset, goal or set of dials runs on it at once, with no new capture |

Every visit has a `simulation_id`, kept 24 hours, which `compare_variants` takes.

## A local or behind-login page: the whole visit

`simulate_visit` cannot reach localhost, a private network or a page behind a sign-in. The page is captured where it
runs and sent as one bundle:

```
open_upload {file_type: "zip"}
  -> run the one-line capture command it returns (it captures the page on desktop and mobile and sends the bundle with --put-url-file)
  -> simulate_visit {local_survey_upload_id: "upl_…", viewports, priorities, preset | goal}
  -> reuse the returned survey_id for every follow-up on the same version
  -> compare two versions with compare_variants {goal: "visit"} on identical settings
```

The bundle (`heatshot-local-survey/1`) is a zip containing a `manifest.json` and, per viewport, the page's screens at
its rest positions down the page (the top, then every half screen, the last at the page's end), each one screen at CSS
scale, with the boxes and text of the page's elements read from the page itself. On a page that scrolls an inner panel
(an app layout under a fixed header) a screen is that panel's height, and each picture is the whole viewport. The visit
is simulated from it exactly as from a captured public page. One bundle is at most 25 MB; the upload link takes one
file once, within 15 minutes; the upload id and the survey made from it are readable for 24 hours, and the files are
deleted within 48 hours.

A signed-in page is walked with `--storage-state` (a Playwright storage state saved from a signed-in browser) or
`--header`; neither is written into the bundle. Password, one-time-code and card fields are painted over on every
screen while they hold a value, and whatever `--mask` names always is; the text of both is left out of the bundle. A
one-time-code field without `autocomplete="one-time-code"` is not recognised as one: name it in `--mask`. `--do` puts
the page in a state first (a click, typed text, focus). `--selectors` captures the boxes of the CSS selectors you will
name in `priorities` or `goal`: on a bundle, a `selector` is found only when it was captured.

The visit of a local page is the visit of its current build. After the page changes, capture it again and send a new
bundle: a `survey_id` holds the version it was made from.

## One screen of a local page

For a single screen on localhost, a private network or a local file:

```
capture desktop (1440x900) and mobile (390x844) PNG screenshots of the first screen
  -> open_upload {file_type: "png", file_name: "desktop.png"} (returns upload_id and a one-line shell upload command)
  -> run the upload command to PUT the file
  -> analyze_image {upload_id: "upl_…", viewport: "desktop", over_time: true, priorities: [...]}
```

Repeat for mobile with `viewport: "mobile"`. For a live public page, `analyze_url` captures desktop and mobile screens
itself. For an image or PDF attached directly in chat, use `import_file`.

## The tools

| Tool | What it does | Facts |
|---|---|---|
| `simulate_visit` | the whole visit of one page, desktop and mobile | `url`, `local_survey_upload_id` or `survey_id`; `priorities`, `goal` + `found_when`, `preset` or `dials`, `panel`, `max_seconds`, `page_type`; a visit strip per viewport; `survey_id` and `simulation_id` kept 24 hours |
| `analyze_image` | reads one picture, by `upload_id` or public `image_url` | takes `content_type`, `viewport`, `priorities`, `over_time`; attaches the heat map |
| `analyze_url` | reads a live public page as screens | desktop 1440x900 and mobile 390x844, 1 to 4 screens down the page (`max_screens`); takes `priorities`, `over_time` |
| `open_upload` | opens a one-time link for a local file | `file_type` png, jpeg, webp, pdf, or zip for a visit bundle; returns `upload_id`, an `upload_url` and a one-line shell `command`; nothing is sent until the file is PUT to the link; one link takes one file, within 15 minutes; the id works for 24 hours |
| `import_file` | takes an image or PDF attached in chat | returns an `upload_id` for `analyze_image` |
| `compare_variants` | judges versions against each other | goals: `balanced` (joint attention, clarity, and creativity Pareto check), `visit` (whole visits), `hierarchy` (the named elements), `creativity` (design originality beyond `srd`), `focus`, `target`, `text_load`; one control and up to 10 variants |
| `get_inspiration` | real designs of the same kind of screen, as pictures | by `kind` and `query`, or by `analysis_id` and `finding` (including `LOW_DESIGN_CREATIVITY` and `CREATIVITY_FOCUS_TRADEOFF`); `ranking: "pareto"` (Attention x Creativity leaders, alias `balanced`) or `"creativity"` with `min_creativity` (`0.0-10.0`, set to `creativity_target_band[0]`; fallback rows carry `below_min_creativity: true`); `task_intent` brings the examples closer; `detail: true` adds where people look first on each and, with weighted `priorities`, your areas' counterparts on it by role; `renders: "overlay"` adds each example's heat map; picture links last an hour |
| `analyze_session` | reads one real recorded visit | uploaded recording (`upload_id`) or PostHog Cloud session (`connector`); answered in `simulate_visit`'s shape to compare beside simulated visits |
| `rescore_areas` | measures any box marked on a stored analysis | small, instant answer; with `cls` it compares the area with typical elements of that class; `viewport` and `screen` for a page analysis |
| `get_findings` | every finding of a stored analysis, with its evidence | each finding carries its `get_inspiration` request |
| `list_elements` | lists the elements it finds on a picture, with ids | |
| `get_analysis` | every number of one screen, or of a visit or comparison by its id | long |
| `get_report` | a link to a visual report for a person | valid 1 hour |
| `rank_preference` | orders versions by which people are likely to prefer by looks | made for distinct creatives such as ad variants |
| `get_job` | the state and answer of a background job | a fresh page capture, a batch |
| `submit_batch` | many designs at once | |
| `send_feedback` | tells the service how an answer served | |

**Content types**: `web` (default), `mobile`, `ad`, `poster`, `packaging`, `shelf`, `ecommerce`, `thumbnail`,
`natural`, `serp`, `graphic-design`, `infographic`. The type decides which reference designs a verdict compares
with. **Viewport**: `desktop` or `mobile`.

Every answer ends with its next calls, with that answer's own arguments filled in. Analyses are kept for 24 hours
under their `analysis_id`, visits under their `simulation_id`, captured pages under their `survey_id`.

## Comparing versions

**`compare_variants` with `goal: "visit"`** compares whole visits, on desktop and mobile. Each version is `{url}`,
`{survey_id}` or `{simulation_id}` (a local page: the `survey_id` its bundle gave). `target_text` (or `target`) on the
control names the key element looked for, `priorities` the elements followed through every version's visit;
`viewports`, `preset`, `max_seconds` and `found_when` apply to every version. It reports, goal first: reach of the
key element and whether it is found, give-up, then reading, scroll depth and time on page, per device; a winner only
beyond the smallest real difference, otherwise "no resolvable difference" with the margin.

A visit comparison is like with like only when the versions are simulated on the same settings: the same viewports,
the same priorities, the same goal and `found_when`, the same preset or dials, the same `max_seconds`, the same panel.
A difference in settings shows up as a difference in the visits.

**`compare_variants` with `goal: "hierarchy"`** compares one screen of each version on the named elements (`priorities`,
one list for every version, found on each version's own screen). **`compare_variants` with `goal: "balanced"`** checks
attention/clarity and Design Creativity jointly — declaring `"pareto_better"` only when both axes hold or improve, and
flagging `"blandness_regression"` (Focus gained while creativity dropped beyond `srd` or below `archetype_target_band[0]`)
or `"clutter_regression"` (creativity rose while Clarity or primary-action 3s visibility collapsed).
**`compare_variants` with `goal: "creativity"`** compares Design Creativity beyond its `srd` while flagging Focus,
Clarity, or primary-action regressions. Every comparison reports control vs. variant creativity, delta, and `resolved`
status regardless of goal. Items by `analysis_id` (no new run), `upload_id` or `image_url`. The other one-screen goals:
`focus`, `target` (every item names its target), `text_load`.

The two comparisons answer different questions: the first screen, and the visit. A version can win the first screen
and lose the visit (its key element is seen at once but nobody reads on), or the reverse.

## Naming the elements that matter (`priorities`)

One to six elements, each with:

| Field | Meaning |
|---|---|
| `label` | a name; the answer and the comparison use it |
| how it is found | `box` `[x0, y0, x1, y1]` in fractions of the picture; or `text` (its visible words); or `id` from `list_elements`; or `selector` (`analyze_url` and `simulate_visit` on a page) |
| `class` | heading, text, button, nav, image, field, logo, price: the element is compared with elements of that class and size |
| `weight` | how much it matters; the answer orders its advice by it. It is not a share of attention to reach |

For each, a screen reading gives its place in the viewing order, its share, the chance it is seen within 3 s and a
verdict; a visit gives the share who see it and when, and, for text, the share who read it.

## How the numbers behave

- **The box decides the number.** On one real screen the same button read 2.6% of attention when found by its text
  and 3.3% by its full box from the page; the same headline read "typical" (6.8%) by its text and "needs work"
  (3.0%) by its tight box. Both are right: they are different areas.
- **A selector's box follows the element.** A full-width row reports its whole width even when its text is short;
  a heading that wraps reports its full width, a one-line heading only its text.
- **A bigger box holds more attention by its size.** On one real page a button that gained an icon grew 19% wider:
  the comparison said +17%, typical to strong; measured with the same box on both versions the gain was 4% to 6%.
- **The top of a screen is where eyes land first.** An element moved up gains by position.
- **A new main control gains by itself.** On one real page a concept looked like +53% on its button until the old
  layout with only the new button was measured and did the same.
- **The margin on one screen.** A difference smaller than 15% of the larger share, or 4.5 focus points, is within
  what the model tells apart. A comparison says per element: gained, lost, or no clear difference, and names a winner
  only beyond the margin. "No clear difference" can be a trade: one element gained what another lost.
- **The margin of a visit is its `srd`**, given with every headline number. A visit comparison names a winner only
  beyond it.
- **A screen comparison lists the named elements and one summary line** (focus, top area, words, contrast). What
  happens outside the list shows only in `rescore_areas`. On one real screen every named element had gained, and the
  area behind them still held 46% of attention.
- **With stored analyses on both sides, each version is compared on its own elements**, matched by their place in
  the list. A box given once for all versions does not follow an element that moved; `text` does.
- **A `text` that appears more than once on a screen is ambiguous.** On one real page a price shown three times
  read 0.2% in one version and 2.4% in another, and that artefact decided the declared winner.
- **A comparison that mixes a stored analysis with a new upload and one shared list** refuses a listed element that
  has neither text nor a box of its own.
- **A winner can be declared on a light element.** In one comparison the version named the winner had gained only
  on a weight-1 element; the weight-4 element showed no clear difference.
- **Weights appear rescaled** in a comparison (3, 2, 2 becomes 43, 29, 29).
- **A verdict compares within a class and size.** A paragraph holds more than a button by its size; a text link
  named as a `button` is compared with buttons.
- **`TARGET_NOT_SEEN_3S` uses one fixed bar** (seen within 3 s by half of viewers) for any element. A small button
  can be "strong" against buttons of its size and still carry it.
- **A finding describes, it does not know intent.** A background dimmed on purpose reads as low contrast.
- **The contrast score is one number for the whole screen** and moves when what is on the screen changes. The lines
  below their contrast target are listed one by one.
- **Examples are often marked "closest available: it does not clear the goal".** When none clears it, the whole
  kind of screen is weak on that point.
- **Focus rewards concentration.** A screen with one object on it scores high. Read Focus alongside `creativity.score`
  and `archetype_target_band` so a plain single-button screen never masquerades as a strong landing hero.
- **Creativity findings separate blandness from focal clutter.** `LOW_DESIGN_CREATIVITY` fires when `creativity.score`
  sits below `archetype_target_band[0]` (and escalates when a rich archetype has high Focus alongside an ultra-bland
  screen); `CREATIVITY_FOCUS_TRADEOFF` fires when a high-creativity screen (`>= 7.5`) needs tighter focal hierarchy
  around the primary action without removing its creative visual craft. On live URLs (`mode: "visual+live"`), `live_bonus`
  is bounded and gated on pixel-verified visual richness so blank or hidden canvases add zero score.
- **A visit follows the page as built.** What is below the first screen is reached only by those who scroll there;
  an element reached by few is seen by few, however strong it is on its own screen.
- **Reading and scanning are different visits.** A page can hold the eye on its first screen and still be scanned
  past; `read_share` and the reading spans show which blocks are read.

## What it measures, and what it does not

Attention and simulated visits measure whether elements are reached, seen and read over time. They do not measure
whether a message is understood, whether a design makes sense to a person, whether a control works, which version
people like, or whether anyone acts.

Its verdicts compare with existing designs. Something unlike them has no reference group of its own: it is read
against what is typical.

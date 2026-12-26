---
name: ad-audit
description: >-
  Pre-tests static ad creatives (social feed ads, stories, display banners, posters) with Heatshot
  before they run: where people look first, whether the product, headline, offer, logo and call to
  action are seen in the first one and three seconds, how much text the ad asks people to read, and
  which of two or more versions puts attention on what matters (analyze_image with content_type "ad",
  then compare_variants). Use when checking, auditing, comparing or improving a static ad, a banner or
  an ad creative. It reports attention and clarity, never clicks, conversions or sales.
---

# Ad audit

A static ad is one picture that has about a second to be understood. This skill reads an ad the way people will meet
it: what the eye lands on first, what is seen within one and three seconds, what is read, and what pulls the eye away
from the things the ad is for. Then it compares the versions you make, and says which one is stronger only when the
difference is larger than the measurement resolves.

## What it measures, and what it never claims

Heatshot predicts human visual attention. On an ad that means: the order people look in, each element's share of
attention, its chance of being seen by 1 s and by 3 s, the text load at a first glance, contrast and clarity.

It does not measure clicks, click-through rate, conversion, ROAS, reach or sales, and an ad audit never
states or implies a predicted lift in any of them. Say what people will see and read; leave what they will buy to the
campaign's own results.

## The tools this audit uses

- `analyze_image` with `content_type: "ad"`: the reading of one creative. `social`, `social_ad`, `banner` and
  `ad_creative` are accepted as names for the same type. Leave `viewport` unset: the screen-size comparison of web and
  phone elements is not an ad's.
- `open_upload`: a creative that is a file on this machine (it returns the command that sends it and the `upload_id`).
- `list_elements`, `rescore_areas`, `get_findings`, `get_report`: the elements found, other areas measured on the same
  reading, the findings with their evidence, and a shareable report.
- `compare_variants` with `content_type: "ad"`: two or more versions of one creative on one goal.
- `submit_batch` with `content_type: "ad"`: many creatives read one by one (read with `get_job`).

An ad is one picture, so the page tools stay out of this audit: `analyze_url` and `simulate_visit` read web pages that
are scrolled and visited. `get_inspiration` returns screens of websites and apps, not ad creatives, so it is not part
of an ad audit either. Ranking versions by looks (`rank_preference`) is outside this skill for social and display ads:
compare them on attention with `compare_variants`.

## The audit

### 1. Say what the ad is for

Before measuring, write down the two to five things the ad must get across, most important first, and how much each
matters. Usually some of: the product, the headline or main message, the offer or price, the brand's logo, the call to
action. Name each by the words on it when it has readable words, and by its place when it has none (a logo, a product
shot, an icon button): a `box` of `[x0, y0, x1, y1]` in fractions of the picture.

### 2. Read the creative

One creative per analysis, at the size it will run (a square feed ad, a 9:16 story, a 300x250 or 728x90 banner). A
carousel is read card by card; a video ad's still frame reads as that still, not as the video playing.

```json
{
  "upload_id": "<from open_upload>",
  "content_type": "ad",
  "over_time": true,
  "renders": "overlay",
  "priorities": [
    {"text": "Fresh meals in 15 minutes", "label": "headline", "weight": 3},
    {"box": [0.30, 0.35, 0.72, 0.80], "label": "product", "weight": 3},
    {"text": "Get 50% off", "label": "offer", "weight": 2},
    {"box": [0.04, 0.04, 0.22, 0.12], "label": "logo", "weight": 1},
    {"text": "Order now", "label": "call to action", "weight": 2}
  ]
}
```

Use `image_url` instead of `upload_id` for a creative at a public address. When a priority is not found by its words,
`list_elements` on the analysis shows what was detected and where; name the element by its `box` and measure it again
on the same reading with `rescore_areas`, which runs no new analysis.

### 3. Read the numbers

For each priority: its verdict (needs work, typical or strong for its class and size), its share of attention, its
chance of being seen by 1 s and by 3 s, and where it falls in the first-glance order. For the whole ad: what the eye
lands on first, how spread or focused attention is, how much text a first glance has to read, and the findings with
their evidence (`get_findings`).

A strong ad usually has one clear first stop, reaches its product and message within the first second or two, and
asks for little reading. A weak one spreads attention over decoration, puts the offer or call to action where few
people look in time, or carries more text than a glance can take in.

### 4. Change one thing

Pick the weakest priority with the highest weight and make one change that addresses it: size, contrast, position,
cropping of the product, fewer words, less competing decoration, a clearer call to action. Make the change with your
own design or image tool; Heatshot measures, it does not edit. Change one thing per version, so each difference has
one cause.

### 5. Compare the versions

Compare like with like: the same size and format, the same priorities in the same order, the same goal.

```json
{
  "content_type": "ad",
  "goal": "hierarchy",
  "control": {"analysis_id": "<the first reading>", "label": "current"},
  "variants": [{"upload_id": "<the new version>", "label": "bigger offer"}],
  "priorities": [
    {"text": "Fresh meals in 15 minutes", "label": "headline", "weight": 3},
    {"box": [0.30, 0.35, 0.72, 0.80], "label": "product", "weight": 3},
    {"text": "Get 50% off", "label": "offer", "weight": 2}
  ]
}
```

`goal: "target"` (each version with its `target_text` or `target`) compares attention on one element, `goal: "focus"`
how concentrated attention is, `goal: "text_load"` how much a first glance has to read. A version is stronger only
when the difference clears the margin the answer gives; inside the margin, say the versions read the same and try a
more decisive change.

### 6. Report

Write the result for a marketer, in plain words:

- what the ad is for (the priorities and their weights);
- what people see first, and in what order;
- each priority's share of attention and its chance of being seen by 3 s, with its verdict;
- the text load and the main findings;
- the change made, the comparison and its margin, and which version is stronger, or that they read the same;
- the next change worth testing.

Keep every sentence to attention and clarity: what is seen, what is read, what competes for the eye.

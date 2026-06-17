# SBS Maths Lesson Plan — AY2026/27

A whole-year lesson plan tracker for the SBS International School Chiangmai Mathematics Department, covering Year 7 through Year 13 (Cambridge Lower Secondary, IGCSE, Additional Maths, AS & A Level).

**Live site:** add your GitHub Pages URL here once deployed, e.g.
`https://yourusername.github.io/sbs-maths-lesson-plan/`

## What this is

A single-page interactive lesson plan mapped to the SBS school calendar (AY2026/27), showing:

- All units/chapters per year level, split across Quarters 1–4
- Period and week allocations based on the actual school calendar (10 weeks Q1, 6 + 2 exam weeks Q2, 12 weeks Q3, 9 + 2 exam weeks Q4)
- Tick boxes to mark units as completed
- A short remarks field per unit, for notes on incomplete or carried-over lessons
- Live progress bars per year level and overall
- A "Send Email to HOD" button per year tab that opens Gmail pre-filled with a progress report

## Year levels covered

| Tab | Course |
|---|---|
| Year 7–9 | Cambridge Lower Secondary Mathematics |
| Year 10 IGCSE | Cambridge IGCSE Extended Mathematics (0580) |
| Year 10 Add Maths | Cambridge IGCSE Additional Mathematics (0606) |
| Year 11 IGCSE | Cambridge IGCSE Extended Mathematics (0580) — exam year |
| Year 11 Add Maths | Cambridge Additional Mathematics (0606) — exam year |
| Year 12 | Cambridge AS Level Mathematics (9709) — Pure Maths 1 + Probability & Statistics 1 |
| Year 13 | Cambridge A Level Mathematics (9709) — Pure Maths 2 & 3 + Probability & Statistics 2 |

## How progress saving works

Tick boxes and remarks are saved using the browser's `localStorage`. This means:

- Progress is **per device, per browser** — it is not synced across computers
- Clearing browser data/cache will erase saved progress
- Each teacher should bookmark the link and use the same browser/device to track their own classes

## Sending progress to the Head of Department

Each year-level tab has a "Send Email to HOD" section at the bottom. It opens a Gmail compose window addressed to `rochelle.v@sibs.ac.th`, pre-filled with:

- Teacher name and date
- Completion percentage for that year level
- A full list of units with done/not-done status and any remarks

You still need to click **Send** inside Gmail — this only pre-fills the draft, it does not send automatically.

## Updating content

All content lives in a single `index.html` file. To update a unit, quarter, or add a year:

1. Open `index.html` in any text editor
2. Find the year panel by its `id` (e.g. `id="y10add"`)
3. Edit the unit name, period count, or quarter dates directly in the HTML
4. Commit and push the change — GitHub Pages updates automatically within a minute or two

## Deployment

This repo is hosted via **GitHub Pages**, serving `index.html` directly as a static site. No build step or server is required — it's pure HTML, CSS, and JavaScript.

To redeploy after changes:
```
git add index.html
git commit -m "Update lesson plan"
git push
```

GitHub Pages will automatically rebuild the live site.

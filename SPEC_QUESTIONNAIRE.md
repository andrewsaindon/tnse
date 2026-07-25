# Day Planner Spec Questionnaire

This document collects every decision needed to build the planner's **algorithmic design spec** — the set of if-this-then-that rules that let the pipeline render a polished PDF from a data file with no design judgment calls at render time.

**How to use this doc:**

- Every question has an `Answer:` line. Fill it in from the previous project where the answer already exists, and take the rest to the client.
- Precise answers beat vague ones: "12pt Inter Semibold, #FFFFFF on #041E42" is a rule; "make it look clean" is not.
- If the honest answer is "whatever looks good," write that — those become the decisions we lock in together during design review, and they get written back into this doc.
- Once complete, this document *becomes* the first draft of the design spec. Nothing here should ever need to be re-decided in a future quarter.

Legend: 🔑 = blocking (needed before any build starts) · ⭐ = core density/placement rule (the "100 loops" killers)

---

## 1. Deliverable & Print Spec

These shape the page geometry and must be right from day one — everything else is laid out inside these boundaries.

1.1 🔑 What is the final deliverable? (Digital PDF only / PDF sent to a print shop / both — and if both, are they the same file?)
> Answer:

1.2 🔑 Page size and orientation? (e.g., US Letter landscape, Tabloid, A4, custom)
> Answer:

1.3 If professionally printed: bleed and safe-margin requirements? Binding type (coil, staple, none)? Does binding require an inner gutter margin?
> Answer:

1.4 Single pages or facing spreads (e.g., month across two pages)?
> Answer:

1.5 Color: any print-shop color profile requirements, or is standard RGB PDF fine?
> Answer:

1.6 Roughly how many pages is the finished quarter planner? (Helps validate structure below.)
> Answer:

---

## 2. Brand & Design Tokens

Every value here becomes a named token in the codebase. Ranges and "ish" answers get locked to exact values at design review.

2.1 🔑 Full brand color palette with exact hex values, and each color's role (primary, accent, backgrounds, text-on-dark, etc.)
> Answer:

2.2 Are there colors that must NOT be used, or team/league brand restrictions (e.g., opponent brand colors prohibited)?
> Answer:

2.3 🔑 Fonts: exact family names and weights for headings, body, and calendar-cell text. Do we have licensed font files we can embed in the PDF?
> Answer:

2.4 Logo files: which versions exist (full lockup, icon-only, light/dark variants)? Minimum size and clear-space rules? Where does the logo appear (cover, every page, monthly headers)?
> Answer:

2.5 Iconography: are event types marked with icons (plane for travel, puck for games…)? If yes, do icons exist or do we create them, and in what style?
> Answer:

2.6 Photography/graphics: does the planner use photos, textures, or decorative graphics anywhere (cover, month dividers)? Who supplies them each quarter?
> Answer:

---

## 3. Document Structure

3.1 🔑 Which views are included, and in what order? (Cover / quarter overview / monthly / weekly / daily / notes pages / anything else)
> Answer:

3.2 How is "the quarter" defined — calendar quarter, blocks of the season schedule, or arbitrary date ranges the club picks?
> Answer:

3.3 Monthly view: one month per page (or spread)? Weekly view: one week per page? Daily view: how many days per page?
> Answer:

3.4 Do all three views repeat for the whole quarter (e.g., 3 monthly + 13 weekly + 90 daily pages), or is it structured differently?
> Answer:

3.5 What goes on the cover? What changes on it each quarter (title text, dates, imagery)?
> Answer:

3.6 Page furniture: page numbers, footer text, "Q3 2026" running headers — what appears on every page and where?
> Answer:

---

## 4. Calendar Grid Rules

4.1 🔑 Week starts on which day? (Monday vs Sunday)
> Answer:

4.2 Are weekends styled differently (shading, column width)?
> Answer:

4.3 Monthly view: how are leading/trailing days from adjacent months shown — grayed out with their events, grayed out empty, or blank cells?
> Answer:

4.4 Are all calendar rows equal height, or can a row grow when its week is busy? (This interacts heavily with the density rules in section 6.)
> Answer:

4.5 Day-number placement and style within a cell (corner, size, weight)? Is "today"/current-week ever highlighted, or is this a static document?
> Answer:

---

## 5. Event Taxonomy

The complete vocabulary of things that can appear on a day. Every type gets a defined visual identity so no event ever gets an improvised style.

5.1 🔑 List every event type that can appear. (Known candidates: home game, away game, practice, morning skate, travel day, day off, team event, media day, community event. What else?)
> Answer:

5.2 🔑 For each type: its visual identity — background color, text color, icon, and label format. (e.g., "Home game = filled navy block, white text; Away game = outlined block, navy text")
> Answer:

5.3 How are games labeled — opponent full name, city, or 3-letter abbreviation? Do we show opponent logos (and are we allowed to)?
> Answer:

5.4 Time format: 24h or 12h? Are times shown for all event types or only some? What about TBD times?
> Answer:

5.5 Home vs away: besides styling, is there any other distinction (e.g., "@ DAL" vs "vs DAL" convention)?
> Answer:

5.6 Multi-day items (road trips, tournaments, bye weeks): shown as a spanning bar across days, or repeated on each day?
> Answer:

5.7 Is there a priority order among types — if a day has a game AND an event, which is visually dominant?
> Answer:

---

## 6. Density & Placement Rules ⭐

**The heart of the spec.** These answers become a decision table implemented in code, so a crowded day in any future quarter renders by the same rules automatically. Answer for the **monthly view** first; sections 7–8 cover the other views.

6.1 ⭐ What is the maximum number of events that has ever realistically landed on a single day? (Sets our worst-case tier.)
> Answer:

6.2 ⭐ Fill in the tier table — for a monthly-view day cell, what changes as event count grows?

| Events in day | Entry height / font size | What's shown per entry (time? icon? full title?) | What gets dropped or shortened first |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5+ | | | |

> Answer (fill table above, add rows if needed):

6.3 ⭐ Within a day, how are events ordered — chronologically, or by priority (games always on top)?
> Answer:

6.4 ⭐ Truncation: when a title is too long for its line, what happens — ellipsis, defined abbreviation, wrap to two lines, or shrink font? Is there a minimum font size below which we must never go?
> Answer:

6.5 ⭐ Abbreviation dictionary: list every standard short form from the previous build (e.g., "Practice" → "PRAC", "Morning Skate" → "MS", opponent codes). This becomes a lookup table.
> Answer:

6.6 ⭐ If a day genuinely cannot fit everything even at the smallest tier: what's the overflow behavior — "+2 more" indicator, spill into a sidebar, or is this simply not allowed to happen (cell grows / row grows)?
> Answer:

6.7 ⭐ Spacing constants: padding inside a cell, gap between stacked events, minimum tap/read target. (If unknown, we'll lock these at design review — but flag any that were fought over last time.)
> Answer:

6.8 Were there rules about *placement* beyond stacking — e.g., all-day items pinned to top of cell, travel always at bottom?
> Answer:

---

## 7. Weekly View Rules

7.1 Weekly layout: columns per day, or rows per day? Is there an hourly time grid, or just stacked event lists per day?
> Answer:

7.2 How much more detail does weekly show vs monthly (full titles, locations, notes)?
> Answer:

7.3 ⭐ Density tiers for the weekly view — same question as 6.2 but for a weekly day column/row. Where does it break down and what's the rule when it does?
> Answer:

7.4 Does the weekly view have space for free-writing (coach's notes area)? Fixed size or flexible?
> Answer:

---

## 8. Daily View Rules

8.1 Daily layout: hourly schedule grid, agenda list, or structured sections (schedule / notes / lineup)?
> Answer:

8.2 What appears on a daily page for a day with no events — full blank template, or are empty days skipped/condensed?
> Answer:

8.3 ⭐ Any density rules specific to daily (e.g., time-grid rows compress when the day runs long)?
> Answer:

---

## 9. Typography Scale

9.1 The full size ladder: exact sizes/weights/line-heights for — cover title, month name, weekday headers, day numbers, event text at each density tier, footer text.
> Answer:

9.2 🔑 The absolute minimum font size allowed anywhere in the document (readability floor for print).
> Answer:

9.3 Casing conventions: month names and headers — ALL CAPS, Title Case? Event labels?
> Answer:

---

## 10. Edge Cases & Calendar Oddities

Each answer becomes a test fixture that the pipeline is verified against before every release.

10.1 Quarter starts or ends midweek: how are the partial weeks handled in each view?
> Answer:

10.2 Schedule changes after data is received (postponed/moved games): do we re-issue the whole PDF, and is there any "revised" marking convention?
> Answer:

10.3 League breaks (All-Star, bye weeks, holidays): special styling? Are official holidays shown even when the team has nothing scheduled?
> Answer:

10.4 Back-to-back games, doubleheaders, split squads — anything that produces two games in one day, and how it's shown?
> Answer:

10.5 Timezones: are all times local to the team, or shown in venue-local time for away games?
> Answer:

10.6 Anything that spans midnight (late travel arrival) — which day does it belong to?
> Answer:

---

## 11. Data Intake

11.1 🔑 What form does the schedule data actually arrive in — prose email, spreadsheet, schedule-system export? (A sample of last quarter's raw input is worth more than any description.)
> Answer:

11.2 Would the club fill out a simple structured template (spreadsheet with fixed columns) if we provided one?
> Answer:

11.3 For each event, which fields are reliably provided vs sometimes missing? (date, time, type, opponent, location, notes)
> Answer:

11.4 How do corrections/late additions arrive, and how close to the deadline?
> Answer:

11.5 Is any of the data sensitive (internal team events not for public eyes)? Affects where files can be stored and whether the repo stays private.
> Answer:

---

## 12. Approval & Workflow

12.1 🔑 Who has final sign-off — you, or someone at the club? How do they review (printed proof, PDF on screen)?
> Answer:

12.2 What's the turnaround expectation — schedule data received to finished PDF in how many days?
> Answer:

12.3 Once the design is approved, are we allowed to freeze it as golden snapshots — meaning future quarters change *data only* unless the club explicitly requests a design change?
> Answer:

12.4 What does the club's feedback historically look like — precise ("move this 5px") or vibes ("feels cramped")? (Tells us how much interpretation lives in the review step.)
> Answer:

---

## 13. Rules From the Previous Build (Brain-Dump)

Free-form section: every rule, preference, or hard-won decision you remember from the 100 loops that isn't captured by a question above. Don't organize it — just list everything. Each item gets converted into a rule or test in the spec.

> Answer:

---

## What Happens Next

1. Answers get filled in here (from the old project + client conversations).
2. We review the completed doc together and resolve every "whatever looks good" into a locked value.
3. This doc is refactored into the design spec + density decision table + abbreviation dictionary that the pipeline implements.
4. Every edge case named here becomes a synthetic test fixture before the first real quarter runs.

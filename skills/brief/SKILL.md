---
name: brief
description: Write a quarterly foresight briefing on one to four themes, from Envisioning's open research, in a fixed template a client can forward to leadership. Findings first (5 to 7 dated, sourced signals per theme), then marked empty slots for the analyst's calls and the "so what" for one named reader, a "since last quarter" section that reads the previous briefing, and a "what must change" section built on the barrier lenses. A theme can be a technology, a regulation, a market or a social shift. Use when someone asks for a briefing, a quarterly brief, a brief on a theme, "brief me on X", or a sample briefing for a prospect.
license: CC-BY-4.0
metadata:
  author: Envisioning
  version: "0.2.0"
  homepage: https://www.envisioning.com/methodology
---

# Brief

This skill writes one briefing in a fixed template. The engine fills the evidence sections. The analyst writes the judgment sections, which stay as marked empty slots. For a full radar, use the `foresight` skill. For one claim, use `forecast-check`.

Inputs:

- **Themes** (required): one to four. A theme is something the reader owns on their strategy agenda. It can be a technology, a regulation, a market or a social shift. Ask for the missing input.
- **Reader** (optional): one named role, for example "Innovation and Strategy for the group". A role is fine. Without one, write "[READER]" and leave the slot for the analyst.
- **Previous briefing** (optional): its text or URL. Without it, this is a first edition.
- **Horizon** (optional): a year, for the timing of technologies.

The envisioning.com MCP server (`https://www.envisioning.com/mcp`) gives the tools named below. Without MCP, read the same data from https://www.envisioning.com/llms.txt and the Markdown version of each page.

## Standard

A briefing meets all of these, or it does not ship.

1. Findings come first. Five to seven signals per theme. Each has who, what, when, a number and a source link. A signal without a date is cut.
2. The position is two or three calls: "we expect X by [date], 60% likely, and we will know because Y." Each call is one event with a percentage from 1 to 99, a date and the public source that will settle it. Write "will", never "could". Every call is graded when its date has passed.
3. "How our calls turned out" lists every call that has come due, the misses included. "Since last quarter" reports what moved on the calls that are still open.
4. "So what" is written for one named reader.
5. One named analyst signs it. The byline is a placeholder until the analyst fills it.
6. The tool appears once, in the footer. No method tour.
7. The copy follows the Envisioning voice: sentence-case headings, American spelling, no em dashes, no "X, not Y" constructions, no hype adjectives, a fact in every paragraph.

## Rules

1. Every claim links to an envisioning.com or signals.envisioning.com page, or to the primary source a page cites. Use the URL the tool returns. Do not cite a page you did not open.
2. Do not invent verdicts, counts, rates, dates, numbers, quotes, technologies or organizations. If the server has nothing on a point, write "[none found]" in that place.
3. A signal with no number gets "[number missing]". A signal with no date is dropped. The analyst decides on the first.
4. Mark each statement as sourced, inferred or speculative.
5. Never write the sections marked ANALYST. Leave the slot as given.
6. Do not rank forecasters, countries or organizations. Do not state facts about the reader's organization that the reader or their public documents did not give you.

## Steps

1. Frame. Write one line per theme: what it covers and, if the theme is not a technology, which technologies it moves. State your assumption when the user did not say.
2. Scan. For each theme, call `signals_feed` for the last 90 days (or since the date of the previous briefing) and `search_site` on the theme. Open the pages you will cite. Collect candidate signals with who, what, when, a number and a link. Keep the best five to seven.
3. Map. Find the technologies the theme moves: `search_technologies` on the theme, then `get_technology` for the 3 to 6 strongest, `related` for the top 2, and `graph_neighbors` for the drivers (what pushes or holds each one back) and typed relations. Call `get_page` on `/technologies` to read what is trending. When several hubs cover one technology, read the canonical node (`get_technology` with `canonical: true`).
4. Barriers. For each mapped technology, read the barrier lenses in `get_technology`: five lenses, each scored 1 (none) to 5 (blocking), the main barrier and the pages that show it. Where a technology has no barrier scores, say so.
5. How our calls turned out. List every call from the previous briefing whose date has passed, by due date. Keep its wording, percentage and date. Copy the verdict from the briefing's "Hindsight verdicts" record, with the source that settled it. Never grade a call yourself: without a verdict, write "[not graded yet]". Leave no miss out. If no call has come due, write "No call has come due yet. The next one is due [date]." Give no hit rate below 20 graded calls.
6. Since last quarter. If a previous briefing is given, read it. List each call that is still open and each technology it named. For each, say what moved since, with a dated source, and mark it held, moved or no news. Without a previous briefing, write "First edition. Calls start here."
7. Confidence. Pick the 2 or 3 claims that drive the timing. Call `search_hindsight` and open the closest forecasts with `get_hindsight_claim`. Report verdicts as published. Quote a hit rate only where Hindsight publishes one (20 or more graded claims, with its interval). Say when the record is thin.
   - Keep each previous call’s wording, date, deadline and resolution rule. Append changes with dates. Keep internal calls in the private briefing. Never send a sample or put private details in public searches.
   - For each timing claim, link the closest relevant dated public forecast and its published verdict. Compare it with a newer independent observation. Cite the date, market, unit and source. Include contrary evidence. Distinguish readiness from adoption and assessment dates from export dates.
   - If comparable data exist, extend the prior trend to the target date. Show the inputs, cutoff and calculation. Label comparisons chosen after the outcome as retrospective. Never use a later model as a historical baseline.
   - Identify a documented obstacle to adoption and one observable change that would warrant review. For any gap, write [none found] and say what is missing. Explain scope differences before drawing conclusions.
8. Write the briefing in the template below. Fill the evidence sections. Leave the ANALYST slots empty.

## Template

Copy this structure. Text in square brackets is a slot or an instruction.

```
# [Theme or themes]: briefing for [quarter and year]

By [ANALYST: name and role]
For [READER: one named role]
Period covered: [from date] to [to date]

## What we found

[One block per theme. Five to seven signals per theme, newest first.]

**[Theme]**

1. [Date] [Who] [what happened], [number with unit]. [Source link]
2. ...

## Our position

[ANALYST: two or three calls. Leave empty.]

1. We expect [one event, with a number] by [date]. Likelihood: [1 to 99]%. We will know because [public source and what it will show].
2. ...

## How our calls turned out

[Each call that has come due: its wording, percentage and date, then hit, miss or [not graded yet], and the source that settled it. Or "No call has come due yet. The next one is due [date]." Leave this section out of a first edition.]

## Since last quarter

[Each open call with: held, moved or no news, and a dated source. Or "First edition. Calls start here."]

## So what for [READER]

[ANALYST: what the evidence changes for this reader over the next 90 days, even if the decision stays the same. Leave empty.]

## What must change

[One block per theme.]

**[Theme]**

| Technology | Main barrier | Lens scores (1 to 5) | What pushes or holds it back | Source |
| --- | --- | --- | --- | --- |
| [name, linked] | [lens] | [five scores] | [drivers from graph_neighbors] | [link] |

## How far to trust the timing

[For each timing claim, give the prior forecast and verdict, new evidence, trend comparison, adoption constraint and review trigger. Link sources and flag gaps.]

---
Made with Signals: [N] signals read, [M] technologies checked. https://www.envisioning.com/contact
```

Fill the footer counts from what you opened. Do not round them up.

## Several themes

With two to four themes, repeat "What we found" and "What must change" per theme, and write one shared position and one "so what". If the themes pull in different directions, say so in the first line of "What we found" and leave the choice to the analyst.

## Check before you hand it over

- Every signal has a date.
- Every number traces to a page you opened.
- Every ANALYST slot is empty.
- Every call that has come due is listed, the misses included.
- Headings are sentence case. No em dashes or en dashes. No "X, not Y".
- The tool appears once, in the footer.

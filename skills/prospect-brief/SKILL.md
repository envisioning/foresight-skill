---
name: prospect-brief
description: Draft a custom sample briefing for a prospect before any call. Reads the lead in Starlings (record, past projects, offers, calls), proposes two or three themes in the prospect's own words, stops for the owner to confirm them, runs the brief skill on each theme, checks every source link, and writes the draft into Starlings Docs with the analyst sections empty and the calls listed for Hindsight. The agent sends nothing. Use when someone asks for a sample briefing, a pitch briefing or a prospect brief for a lead.
license: CC-BY-4.0
metadata:
  author: Envisioning
  version: "0.1.0"
  homepage: https://www.envisioning.com/methodology
---

# Prospect brief

This skill turns one Starlings lead into a draft sample briefing, made before any call. It uses the `brief` skill for the evidence. The analyst writes the judgment. The agent sends nothing.

It needs two tools:

- The Starlings connector for your workspace (`search`, `open`, `docs_write`), and a Granola connector when the lead's calls are in Granola.
- The envisioning.com MCP server (`https://www.envisioning.com/mcp`), or its Markdown pages when MCP is not available. The `brief` skill uses it.

Input: one lead (a name, or a Starlings link) and, optionally, the quarter. Without a quarter, use the last full quarter. Ask for the lead if it is missing.

## Rules

1. Use only what the prospect told us or published. No claims about their internal plans from any other source. Every theme carries its provenance.
2. Never ship a sample below the briefing standard in the `brief` skill. A weak sample loses the prospect for good. A thin draft is reported as thin.
3. Nothing is sent. No email, no message, no share link. The owner sends it, personally.
4. Do not write the sections marked ANALYST: the position, the "so what" and the byline.
5. Do not put the prospect's name in the briefing's title, in the calls or in the Hindsight record. The document path carries the organization. The title and the calls carry the themes only.
6. Do not invent facts, numbers, dates or sources. Where the research has nothing, write "[none found]".
7. Copy follows the Envisioning voice and the humanizer rules: sentence-case headings, American spelling, no em dashes, no "X, not Y" constructions, no hype words.

## Steps

### 1. Read the lead

In Starlings, `search` for the lead and `open` its record. Read, in this order:

- The lead and its organization: notes, status, contacts.
- Past projects and offers for the same organization.
- The calls: summaries first, then the transcripts of the one or two most relevant calls. Use Granola for calls that are only there.
- If there is no record, read the prospect's public strategy: annual report, recent announcements, their own site. Say in the proposal that the source is public.

Write down what the prospect said they care about, in their words. Keep a short quote or a close paraphrase, and where it came from (call and date, offer, document, public page).

### 2. Propose the themes, then stop

Propose two or three themes. A theme is something the prospect owns on their strategy agenda: a technology, a regulation, a market or a social shift. An event is not a theme.

For each theme give:

- The theme in the prospect's own words.
- The provenance: where they said it, with the date.
- The technologies you expect it to move.
- One line on why it fits this quarter.

Then stop and ask the owner to confirm, change or drop each theme. Do not run anything else before the answer. If the owner changes a theme, use the new wording as given.

### 3. Register the confirmed themes for research

For each confirmed theme, add it as a briefing theme, so that the research loop refreshes its technologies first. Use the documented intake command in the core repository, from a checkout with the CMS credentials:

`pnpm research:intake --add-theme <slug> --title "<theme>" --description "<what it covers: the regulation, sectors and regions>" --due <briefing date> --resolve`

Rules for this step:

- The slug and title name the theme, never the prospect.
- Run it only for themes the owner confirmed. A theme the owner has not confirmed is stored with `--inactive`, or not at all.
- If the agent has no access to the core repository, skip this step and list the theme slugs, titles and descriptions in the log, so the owner can run it. Say that you skipped it.
- Do not edit a priority file in a repository. The `briefing_themes` table is the only place.

### 4. Run the brief

Run the `brief` skill (or the `brief` MCP prompt) once with all confirmed themes, for the quarter. Pass the reader as the role the prospect holds, if the record names one, else leave "[READER]". There is no previous briefing, so it is a first edition. The `brief` skill returns the evidence sections and the empty ANALYST slots.

### 5. Check every source

Open every link in the draft. A link that does not open, or that does not say what the signal claims, fails.

- Drop a signal whose link fails, unless another link supports it.
- Drop a signal that no longer has a date, a who, a what and a source.
- Count what is left per theme. If a theme has fewer than five signals, say so at the top of the draft. Do not pad it. If the draft is below the standard overall, stop and report that to the owner instead of writing it as ready.
- Update the footer counts to what you opened.

### 6. Write the draft into Starlings

Use `docs_write` to create `/work/briefs/<org>-<yyyy>-<qn>`, for example `/work/briefs/<org>-2027-q1`. Use the organization's short slug. If the document exists, do not overwrite it: open it and add a new version only when it is your own draft.

The document holds, in this order:

1. A status line: "Draft for analyst review. Not sent." and the date drafted.
2. The briefing, in the `brief` template, with the evidence sections filled and every ANALYST slot empty. The byline reads "[ANALYST: name and role]".
3. A section "Provenance of the themes": each theme, the prospect's words and where they came from.
4. A section "Calls for Hindsight". It stays empty until the analyst has written the calls. It then holds the block that the Hindsight script prints (see below).
5. A section "Source check": the links that failed and what you dropped.

Set the document to internal visibility. A sample is not public until the owner says so.

### 7. Calls for Hindsight

The analyst writes the two or three calls. The agent does not. Once they exist, the agent records them as follows (the format and the steps are in the Hindsight repository, `scripts/envisioning-calls/README.md`):

1. Write the briefing's calls file in a scratch folder outside the repository, copying each call word for word. Leave `visibility` out, so each call is internal. The briefing id is a stable slug of theme and quarter, never the client's name.
2. From a clone of the Hindsight repository, run `node scripts/envisioning-calls/add.mjs <calls file>`. It validates the file and prints a `hindsight-calls` block. It writes nothing to the repository.
3. Paste that block into the document under "Calls for Hindsight".
4. A call becomes public only when the owner says so, and then through the steps in that README.

### 8. Log on the lead

Add one note to the lead: the confirmed themes, the date drafted, the link to the draft document, and the intake result (themes registered or skipped). When calls exist, add the briefing id and the call ids.

Then tell the owner what is left for the analyst: the position, the "so what", the byline, the calls. Remind the owner that the agent sent nothing and that the owner sends the sample, with a short personal note.

## Check before you hand it over

- The themes were confirmed by the owner before step 3.
- Every signal has a date and a source link that opened.
- Every ANALYST slot is empty.
- The prospect's name is not in the title, the calls or the Hindsight record.
- The document is internal and says "Not sent".
- Headings are sentence case. No em dashes or en dashes. No "X, not Y".

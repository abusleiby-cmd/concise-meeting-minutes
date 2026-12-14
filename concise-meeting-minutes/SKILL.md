---
name: concise-meeting-minutes
description: Produce short, direct meeting minutes (about one page) from a meeting transcript, organised by agenda item, each with a brief discussion summary, its decision and its actions, followed by one action table with owners and due dates. Use when the user wants concise, brief, short, one-page or "to the point" minutes, a meeting summary or MoM from a Zoom, Teams, Google Meet or Otter transcript (.vtt, .srt, .docx, .txt or pasted text), or says minutes should be shorter or more direct. For long, detailed minutes, use the meeting-minutes skill if it is installed.
---

# Concise meeting minutes

The goal is minutes that a busy reader can take in within a couple of minutes. Each agenda item gets a short, general account of the discussion, what was decided, and who does what by when. The result runs to about one page, not several.

Shorter must not mean less accurate. Never invent a decision, owner, date or figure; mark any gap `[to confirm]`. A short record people trust is worth more than a long one they have to check.

## Length rules

- **About one page.** Aim for 300–600 words for a meeting of up to an hour. Never go beyond two pages, however long the meeting. If it doesn't fit, shorten the discussion summaries, never the decisions or actions.
- **Discussion: one to three sentences per item, up to about 60 words.** Cover what was presented, the main views or concerns, the key figures, and why the meeting landed where it did. Write it neutrally and in the past tense, attributed to the group ("Members noted…"). Name a person only as presenter or proposer, or when they dissented.
- **Decisions and actions: one line each.**
- **Leave out** repetition, side-tracks, options that were dropped without consequence, and who said what along the way.
- **Exact facts.** Keep every number, date, amount and name as said.

## Format

Use this structure every time:

```markdown
# [Meeting name] — [DD Mon YYYY]
**Chair:** [name] · **Present:** [names] · **In attendance:** [names] · **Apologies:** [names]

**1. [Agenda item title]**
- **Discussion:** [1–3 sentences: main points, concerns, key figures, reason for the outcome]
- **Decision:** [one line] *(or: No decision; deferred to [when])*
- **Actions:** A1, A2

**2. [Agenda item title]**
- …

**Action items**
| # | Owner | Action | Due |
|---|-------|--------|-----|
| A1 | [name] | [verb-first task] | [DD Mon YYYY / Not set] |

**Next meeting:** [date, time]
```

Shaping each item:
- **Titles and numbering:** use the agenda's titles and numbers if an agenda was given or the chair read one out. Otherwise give each topic a short, plain title in the order it was discussed, and merge a topic that came up more than once into one item.
- **Drop any line that doesn't apply.** An information-only item may have no Decision line, and an item with no tasks has no Actions line.
- **Procedural items** (opening, apologies, approval of previous minutes, declarations of interest) take a single line with no bullets, e.g. "**3. Minutes of 8 Oct 2026:** approved with one correction (proposed Khalil, seconded Odeh)."
- **The action table** lists every action once, numbered in order of appearance; each item refers to its actions by number. If no actions were agreed, write "None agreed" under the heading.

**Boards and committees** (motions, quorum, votes):
- Note quorum in the opening item.
- Write formal decisions as "Resolved: …", with the outcome in brackets, e.g. "(proposed Khalil, seconded Odeh; carried)".
- Show a member's withdrawal for a declared interest in that item's title.
- Keep "noted" and "recommended to [body]" as worded. They are not approvals, and changing the verb changes who decided.

## Steps

1. **Read the transcript.** In caption files (.vtt, .srt), skip the timestamps and cue numbers and treat consecutive lines from the same speaker as one turn. For long files, a few lines of code that strip and merge them saves reading time. If the meeting-minutes skill is installed, its `scripts/clean_transcript.py` does this.
2. **Identify attendees.** Use the user's list if given; otherwise use the speakers, remembering that silent attendees leave no trace. Map labels such as "Speaker 2", "iPhone" or "Conference Room 2" to names only from introductions or unmistakable context; otherwise write `[unidentified]`.
3. **Map the agenda.** List the items, from the agenda or from the chair's transitions ("next item", "moving on to"), with rough timestamps.
4. **Extract per item:** the gist of the discussion, any decision and any actions.
   - **Decision:** the meeting agreed, through explicit agreement, an accepted chair's summary or a vote. "Maybe we should…" is not a decision; it belongs in the discussion, and if it is left unresolved, write "No decision; deferred to …".
   - **Action:** someone was named for a task or accepted it ("I'll do that"). If nobody took it on, write Owner `[to confirm]`.
   - **Dates:** convert relative dates using the meeting date, so "by Friday" said on Monday 14 December 2026 becomes 18 Dec 2026. Keep vague timings as said ("before launch"). If no timing was given, write "Not set".
5. **Draft, then cut.** In each discussion summary, delete anything a participant wouldn't miss.
6. **Check before delivering.** Every agenda item appears, every decision traces to a moment of agreement, every action has an owner and a due date (or the gap is marked), the numbers match the transcript, and nothing is invented. Speech recognition garbles figures ("fifteen"/"fifty"); if context leaves doubt, flag it.

## Deliver

- **The minutes**, in the format the user asked for (Word, PDF, Google Doc or Markdown). Without instructions, write a Markdown file named `minutes-YYYY-MM-DD-<short-title>.md`, or put the minutes in the reply if you can't create files.
- **Up to five points to confirm**, in your reply rather than in the minutes, with timestamps. Include only items that would change the minutes: an unclear figure, an unidentified speaker, a missing owner.
- **Language:** the user's language. Minute a mixed-language meeting in one language, with names spelled consistently.
- **Leave out** small talk, technical trouble, off-the-record remarks and personal matters.

## Example

A 12-minute university research committee meeting (Teams transcript, about 1,200 words of speech) became these minutes:

```markdown
# Research Committee — 12 Nov 2026
**Chair:** Prof. Rania Haddad · **Present:** Dr Hana Jaber, Dr Omar Khalil, Dr Karim Odeh · **In attendance:** Dr Lina Nasser (Secretary), Ms Maya Saleh (Finance) · **Apologies:** Dr Yousef Amr

**1. Opening and quorum:** quorate, with four of seven members present (quorum three).

**2. Declarations of interest:** Dr Odeh declared an interest in item 6 (an applicant is his PhD student) and withdrew for that item.

**3. Minutes of 8 Oct 2026:** approved, with the item 5 deadline corrected to 30 Oct (proposed Khalil, seconded Odeh).

**4. Matters arising**
- **Discussion:** The open-access policy draft was circulated on 20 Oct; two members have commented. The ethics forms revision is with the Legal Office, whose comments are expected by end of November.
- **Actions:** A1

**5. Internal Research Grants Call 2027 (Paper RC/26/14)**
- **Discussion:** Dr Nasser presented the call: $50,000 in total, up to $5,000 per project (about ten awards), with a new one-page impact statement. Finance confirmed the funds, which must be committed by end Nov 2027. Members were open to reserving part of the envelope for early-career researchers, since most past awards went to senior staff, but asked for data first.
- **Decision:** Resolved: call approved as in the paper; opens 16 Nov 2026, closes 31 Jan 2027; early-career reservation to be considered in December (proposed Khalil, seconded Odeh; carried, none against).
- **Actions:** A2, A3, A4

**6. Conference travel grants (Paper RC/26/15)** *(Dr Odeh withdrew)*
- **Discussion:** Three applications were received; two were complete and one lacked the conference acceptance letter.
- **Decision:** Dr Aya Mansour ($1,200) and Rami Daoud ($1,500) approved, total $2,700; Dr Tamer Faris deferred until the letter is received. No objections.
- **Actions:** A5

**7. Annual research output report (for information)**
- **Discussion:** Scopus-indexed publications rose from 112 (2025) to 138 (2026), about +23%, mainly in Business and Science; Humanities was flat. Next year's report should also count book chapters, which Scopus largely misses.
- **Decision:** Report noted, and recommended to Academic Council for publication on the website.

**8. Any other business**
- **Discussion:** The Science building's mass spectrometer has been out of service for three weeks, affecting at least four funded projects.
- **Actions:** A6

**Action items**
| # | Owner | Action | Due |
|---|-------|--------|-----|
| A1 | Dr Lina Nasser | Complete the ethics forms revision after Legal Office comments (carried forward) | Not set |
| A2 | Dr Lina Nasser | Publish the call on the website and email it to academic staff | 16 Nov 2026 |
| A3 | Dr Lina Nasser | Check with HR whether postdocs may apply as principal investigators | Week of 16 Nov 2026 |
| A4 | Dr Lina Nasser | Model a 30% early-career reservation using last year's applications | 10 Dec 2026 |
| A5 | Dr Lina Nasser | Notify the three travel-grant applicants of the outcome | 13 Nov 2026 |
| A6 | Prof. Rania Haddad | Raise the mass spectrometer outage with the Vice President | 16 Nov 2026 |

**Next meeting:** Thu 10 Dec 2026, 10:00
```

Points to confirm given in the reply:
- [06:20] The chair's summary was transcribed as "fifteen thousand", but the paper and Finance say $50,000. The minutes use $50,000.
- [06:34] A telephone participant asked about postdoc eligibility and was never identified.

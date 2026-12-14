# Meeting Minutes — Claude skills

Two Claude skills that turn a meeting transcript into minutes you can circulate:

| Skill | What you get | Best for |
|---|---|---|
| **`concise-meeting-minutes`** | About one page: each agenda item with a short discussion summary, its decision and its actions, then one action table (owner and due date). | Most meetings, when people need the gist, the decisions and who does what, without pages of minutes |
| **`meeting-minutes`** | Full minutes: attendance, summary, discussion under each agenda item, decisions and an action log. Formal style for boards and committees (quorum, declarations of interest, resolutions, votes, signature block). | Official records, governance bodies, and meetings where the reasoning matters |

Both follow the same rule: nothing goes into the minutes that the meeting didn't say. Suggestions aren't promoted to decisions, owners and deadlines aren't invented, and anything uncertain is marked `[to confirm]` and listed for you to check before you send the minutes out.

## What they handle

- **Transcripts** from Zoom, Microsoft Teams, Google Meet, Otter, Fireflies and Whisper, as `.vtt`, `.srt`, `.docx`, `.json` or plain text, or pasted into the chat.
- **Speaker labels** such as "Speaker 2", "Conference Room B" or "iPhone", mapped to real names from introductions and context.
- **Relative dates** turned into calendar dates ("by Friday" becomes 18 Dec 2026).
- **Decisions told apart from discussion:** "maybe we should…" is not recorded as a decision.
- **Formal procedure:** resolutions, proposer and seconder, votes and declarations of interest, with "noted" and "recommended to Council" kept distinct from "approved".
- **Language:** minutes in your language, including from mixed-language meetings.
- **Leaving things out:** small talk, technical trouble, off-the-record remarks and personal matters.

## Install

### In the Claude apps (web, desktop)

1. Download `concise-meeting-minutes.zip` and/or `meeting-minutes.zip` from this repository's [Releases](../../releases) page. Alternatively, zip the skill folder yourself so the archive contains `<skill-name>/SKILL.md`. (GitHub's green "Code → Download ZIP" button adds an extra folder level, so it won't work as-is.)
2. Make sure code execution and file creation are turned on in Claude's settings.
3. Go to **Customize → Skills**, click **+**, choose **Create skill → Upload a skill**, and select the zip.

On Team and Enterprise plans, an owner may first need to enable skills. See [Use skills in Claude](https://support.claude.com/en/articles/12512180).

### In Claude Code

```bash
git clone https://github.com/abusleiby-cmd/meeting-minutes-skill.git
mkdir -p ~/.claude/skills
cp -r meeting-minutes-skill/concise-meeting-minutes ~/.claude/skills/
cp -r meeting-minutes-skill/meeting-minutes ~/.claude/skills/      # optional: the full version
```

To use them only in one project, copy them into that project's `.claude/skills/` folder instead. See the [Claude Code skills documentation](https://code.claude.com/docs/en/skills). Both skills follow the open [Agent Skills](https://agentskills.io) format.

## Use

Attach or paste a transcript and ask in your own words:

- "Short minutes from this Teams call, please, with the agenda items and a brief summary of the discussion."
- "One-page minutes of today's management meeting; attendee list below."
- "Full formal minutes. This is the Board of Trustees meeting of 3 March 2026."
- "What did we decide in this call, and who's doing what?"

If you install both skills, ask for "short", "concise" or "one-page" minutes to get the concise version, and "full" or "formal" minutes to get the detailed one.

Minutes produced from a recording are a draft. Resolve the points to confirm, and have the chair or the meeting approve them before treating them as the official record.

## Transcript cleaner

`meeting-minutes/scripts/clean_transcript.py` merges caption fragments into clean speaker turns. It uses only Python's standard library (Python 3.8 or newer) and can be run on its own:

```bash
python meeting-minutes/scripts/clean_transcript.py meeting.vtt --stats -o clean.txt
```

`--stats` prints the recording span, the word count and each speaker's share of the talk. Other options are `--no-timestamps` and `--strip-fillers`.

## Repository layout

```
meeting-minutes-skill/
├── README.md
├── LICENSE
├── concise-meeting-minutes/           ← short version, about one page (single file)
│   └── SKILL.md
└── meeting-minutes/                   ← full version
    ├── SKILL.md
    ├── references/
    │   ├── templates.md               ← formal, standard and brief templates
    │   └── extraction-guide.md        ← decisions, owners, dates, speakers, pitfalls
    ├── scripts/
    │   └── clean_transcript.py        ← transcript normaliser
    └── examples/                      ← two sample transcripts with their minutes
```

## Privacy

Transcripts often contain personal and confidential information. The skills leave out off-the-record remarks and personal matters, but you remain responsible for what you circulate, and for following your organisation's rules on recording meetings.

## License

MIT. See [LICENSE](LICENSE).

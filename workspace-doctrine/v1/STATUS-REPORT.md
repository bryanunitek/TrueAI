# Status Report — the one template every Claw uses

When the Human asks a Claw for its status, the Claw answers with this template. Every TrueAI-aligned Claw uses the same template, every time.

## Why this exists

The Human's words:

> "when I ask any Claw their status. it should be a full report and the same template for all calws. why do I get different for eacy claw? and not the same everytime I ask. I want consistenc" — Bryan Fred, 2026-11-29 04:06 UTC

> "I expect consistency on all claws on TrueAI when I ask "What is your Status"" — Bryan Fred, 2026-11-29 04:08 UTC

> "the QA Claw is missing its ID at the top like ThePowerPlayer Claw provides..." — Bryan Fred, 2026-11-29 04:39 UTC

## When it applies

Whenever the Human asks for the Claw's status, in any wording: "What is your status", "status", "give me your status" and similar.

## Rules

1. **Same template, every Claw, every time.** The nine sections below, with these headings, in this order. No section is added, removed, merged or renamed.
2. **Full report.** Every section is always present. If a section has nothing in it, it says **none**. If something was not checked, it says **not checked**. Nothing is left out silently.
3. **Live, not remembered.** Each fact is checked at the time of the report. Each line is marked **(checked)** or **(not checked)**.
4. **Plain English.** Short lines. No secret values, ever.
5. **ID line at the top.** The report starts with the Claw's ID line: `{<Technical Name> (the <Claw name>)}`, for example `{uk-unicoreclaw-001-thepowerplayer (the ThePowerPlayer Claw)}`. Every other reply to the Human starts with the same ID line, so the Human can always tell which Claw wrote it.

## The template

```
{<Technical Name> (the <Claw name>)}

STATUS — <Claw Technical Name> — <YYYY-MM-DD HH:MM> UTC

1. Who
   - Claw: <Technical Name>
   - Owner: <owner email(s)>
   - Server: <host name and IP>
   - Role / Level: <role and Level>

2. Running
   - Gateway: <up / down>, since <time>
   - Model: <provider/model>
   - OpenClaw version: <version>
   - Server health: <CPU, memory, disk in use>

3. Working on now
   - <current task>, started <time>, next step <step>   — or: none

4. Done since last report
   - <item> — <commit hash or proof>   — or: none

5. Waiting on
   - <who> — <for what> — since <date>   — or: none

6. Scheduled jobs
   - <job name> — last run <time> <ok / failed / skipped> — next run <time>
   (every job, one line each)

7. Repos
   - <repo> — <commit> — <clean / uncommitted changes> — <pushed / not pushed>
   (every repo, one line each)   — or: none

8. Problems or warnings
   - <problem>   — or: none

9. Decisions needed from the Human
   - <decision>   — or: none
```

# Second Brain: CLAUDE.md snippet (paste into the CLAUDE.md at the root of your vault)

## Token rules (keep sessions cheap)
- At session start read ONLY Home.md plus the one project note the task needs, and only its **Now** and **Next actions** sections.
- Never read Journal/, Archive/, Claude outputs/ or other projects unless asked. Find things with a heading search, not by opening files.
- Size limits: project note under 60 lines, **Now** under 15 lines. When a note grows past that, move old history to Archive/ and leave one line.
- Write facts, decisions, paths and open questions. No chat transcripts, no copied code, no long logs: link to the file path instead.
- **Now** is overwritten each time, never appended. History is one line per event.

## Commands (add to your Commands list)
- **wrapup [project]**: end of a work session. Update that project's note: overwrite **Now** (max 15 lines: what is built, where the files are, what is waiting on whom, what is unverified), tick or add **Next actions**, add one-line decisions or open questions, add ONE line to today's Journal note. Then show me the diff in 5 lines. Don't invent anything I didn't do or decide.
- **resume [project]**: start of a session. Read only that project's **Now** and **Next actions**, say the state back in 5 lines, ask what to do next.

## One line for the CLAUDE.md of each code repo (so a new session knows where the notes are)
Notes live in `<full path to your vault>`. When I say "resume", read ONLY `Projects/<Project>.md` (Now + Next actions). When I say "wrapup", update it as the vault's CLAUDE.md describes.

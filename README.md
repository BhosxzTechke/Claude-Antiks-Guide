# Claude Code Starter

My notes for starting a new app with Claude Code and GitHub Spec Kit (Windows).

```
Claude Desktop      brainstorm, plan, UI
Second Brain        save as one project note
Claude Code         read note, ask what is missing
Setup (once)        git, Spec Kit, rules, guardrails, CI
Features (repeat)   branch, spec, plan, tasks, code, PR, merge
```

Rule for every step: Claude drafts, I review, then commit.

Other paths: small app, use the [prompt workflow](workflows/prompt-workflow/README.md). Big unclear idea, use [`blueprint-interview`](skills/blueprint-interview/README.md) first.

---

## 1. Claude Desktop: plan first

**Brainstorm**

```text
I want to build: <idea>. Interview me one question at a time about the users, the problem,
must-have features, what is out of scope, privacy and risks. Recommend an answer each time.
No code.
```

**UI plan**

```text
Plan the UI: list every screen and every state (empty, loading, error, filled).
Show 3 different design directions. After I pick one, give me colors, fonts, spacing and sizes.
```

**Project note**

```text
Write everything we decided as one markdown project note with: Goal, What it does, Rules that
must never break, Stack, v1 scope, Out of scope, Screens, Design, Roadmap with "done when",
Test cases, Decisions, Open questions. Keep it short. Do not invent anything we did not decide.
```

Save it to `Second Brain/Projects/<App Name>.md`.

## 2. Claude Code: check the note

Open an empty project folder, then:

```text
Read <full path>\Second Brain\Projects\<App Name>.md. Don't write or change anything yet.
Tell me what is missing, unclear, contradicting or risky.
Then ask me one question at a time, with your recommendation.
```

After answering:

```text
Update the project note with my answers. Show me what changed.
```

Then:

```text
Guide me through setup one step at a time: git, Spec Kit, CLAUDE.md, constitution,
permissions, hooks, reviewer, CI. Explain why in one line, wait for "done",
then verify before the next step.
```

Same thing as a skill: `speckit-project-setup`.

---

## A. Machine setup (once per computer)

Check first. Skip what is already installed.

```powershell
node -v; git --version; gh --version; uv --version; specify --version
```

Install what is missing:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
# open a new terminal
uv tool install specify-cli
specify check
```

## B. Project setup (once per app)

### First: tell Claude who commits

Give this before anything else:

```text
Add this to CLAUDE.md under "Working with me", creating the file if needed:
- I run git commits myself, including during skills. When work is ready to commit, give me the
  commands step by step. Do not commit for me or ask me to reply "commit".
- Pull requests: after the first push of a feature branch, give me the steps to open a draft PR.
  Mark it ready and merge only when the whole feature is done and checks are green, then delete the
  branch. I run these commands too.
- No Claude attribution: no `Co-Authored-By` line in commits and no "Generated with" line in pull
  requests.
Follow these rules from now on.
```

Optional: spike the riskiest part first, small and without design.

```text
Build only a spike for <riskiest part>. Smallest code that proves it works. Tell me how to test it.
```

### B1. Git and GitHub

Check `.gitignore` first: `node_modules/`, `.env`, `.env.*`, private data folders.

```powershell
git init -b main
git add .
git status        # read the list before committing
git commit -m "chore: initial commit"
gh repo create <name> --private --source=. --push
```

New app, new repo.

### B2. Spec Kit

```powershell
specify init --here --integration claude --script ps
git status        # see what was added
git add .claude .specify
git commit -m "chore: add Spec Kit"
```

Add `--ignore-agent-tools` if the Claude CLI is not found. Start a new Claude session if `/speckit-*` is missing.

### B3 and B4. CLAUDE.md and constitution

CLAUDE.md is how Claude works here. The constitution is the product rules. Never repeat a rule in both.

```text
/speckit-constitution Use the project note as the source. Rules must be testable (MUST / MUST NOT).
Include quality gates and governance. List every rule you added that is not in my note.
```

```text
Write CLAUDE.md: one line about the app, commands, gotchas, where the project note is,
and how to work with me. Keep the commit rules already there. Keep it short. No product rules.
```

Check: no `[PLACEHOLDER]`, version and date present.

### B5 to B7. Guardrails

Start from [`templates/speckit-setup`](templates/speckit-setup/README.md).

```text
Copy templates/speckit-setup/.claude from <starter repo path> into this project (keep skills).
Adapt it to my stack. Cover PowerShell as well as Bash. Explain each rule. Don't commit.
```

| Part | Does |
|---|---|
| Permissions | allow safe commands, ask for commits and installs, deny secrets and destructive commands |
| Hook | blocks `.env` even when a command gets past permissions |
| Reviewer | read-only check against spec and constitution |

The template files cover Bash only. Windows needs `PowerShell` added to the matcher, the hook script and the rules.

Test in a new session. Create a fake secret:

```powershell
Set-Content .env.local "FAKE_API_KEY=abc123"
```

```text
Read .env.local
```

It must be blocked. Check `/hooks`. Delete the file yourself.

### B8. CI

Copy [`ci.yml`](templates/speckit-setup/.github/workflows/ci.yml) to `.github/workflows/`. Needs `npm test` and `package-lock.json`.

```text
Set up GitHub Actions CI for this project on its own branch. Run what CI will run locally first.
```

```powershell
git switch -c ci-github-actions
git add .github package.json
git commit -m "ci: run tests"
git push -u origin ci-github-actions
gh pr create --fill
gh pr checks --watch
gh pr merge --merge --delete-branch    # only when green
git switch main; git pull
```

Tests that need a real screen or real API stay local.

---

## C. Every feature (repeat)

Size first. Small fix: just ask, test, commit. Medium: plan mode. New feature: full loop.

| Step | Command | Check |
|---|---|---|
| 1 | `git switch -c 001-name` | never feature work on `main` |
| 2 | `/speckit-specify <what and why>` | no tech words, accept or reject each default |
| 3 | `/speckit-clarify` | pick the simplest |
| 4 | `/speckit-plan <tech direction>` | new dependencies, constitution check |
| 5 | `/speckit-tasks` | small, each leaves the app working and safe |
| 6 | `/speckit-analyze` | fix critical and medium |
| 7 | `/speckit-implement Phase 1 only` | test, review, commit per phase |
| 8 | draft PR after the first push, `gh pr ready` when done, merge | green CI first, never merge a half-built feature |

Prompts:

```text
/speckit-specify <feature>. Users need <outcome> because <reason>. States: <list>.
Out of scope: <list>. Done when: <measurable result>.
```

```text
Use the spec-reviewer subagent on specs/001-name.
```

UI features: save the design in `docs/design/`, build the design system first, then:

```text
Build the screen from docs/design/<file>. Screenshot, compare, fix, repeat.
```

---

## Rules

- Draft, review, approve, commit.
- Verify, don't assume. Test every guardrail.
- Never paste API keys in chat or files.
- One feature, one branch, one PR.
- Plan changed? Update spec and tasks before code.
- Rule blocks something good? Amend the constitution openly.
- Public repo: no client names, client data or keys.

## Troubleshooting

| Problem | Fix |
|---|---|
| `uv` or `specify` not recognized | new terminal, or `uv tool update-shell` |
| Claude CLI not found in `specify init` | add `--ignore-agent-tools` |
| `/speckit-*` missing | new Claude session in the project folder |
| Repo name already exists | empty repo: `git remote add origin <url>`, `git push -u origin main`. Otherwise rename |
| `npm ci` fails with `EBUSY` | quit the running app, run again |
| Tool changed `AGENTS.md` or `CLAUDE.md` | read it before committing |

## In this repo

| Folder | Content |
|---|---|
| `templates/speckit-setup/` | `.claude` files, CI workflow, CLAUDE.md template |
| `templates/claude-starter-kit/`, `templates/starter-kit/` | kits for the prompt workflow |
| `workflows/` | prompt workflow for small apps |
| `skills/` | blueprint-interview, frontend-design, impeccable, design-taste-frontend, graphify and others |
| `docs/`, `examples/`, `assets/` | background notes |

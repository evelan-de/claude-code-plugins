# Evelan Claude Code Plugins

The Evelan team's skills, agents and helper scripts for Claude Code: plan a ticket with
Claude and let the office Mini implement it unattended, review code, work with Codex, and a
set of everyday helpers.

**Contents:** [Install](#install) · [Documentation](#documentation) ·
[Autopilot](#autopilot-tickets-implemented-unattended) · [All skills](#all-skills) ·
[Helper scripts](#helper-scripts) · [Working on this plugin](#working-on-this-plugin)

## Install

In Claude Code:

```
/plugin marketplace add evelan-de/claude-code-plugins
/plugin install evelan@evelan-plugins
```

Updates arrive automatically. To refresh by hand: `/plugin marketplace update evelan-plugins`.

To have Claude offer the plugin to everyone who opens a project, add this to the project's
`.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "evelan-plugins": {
      "source": { "source": "github", "repo": "evelan-de/claude-code-plugins" }
    }
  },
  "enabledPlugins": { "evelan@evelan-plugins": true }
}
```

## Documentation

| Document | For | Covers |
| --- | --- | --- |
| [Autopilot for developers](docs/autopilot-developer-guide.md) | every developer | planning a ticket, handing it to the queue, what a run does, PR labels, reviewing the result, blocked runs |
| [Mission control](skills/autopilot/references/mission-control.md) | whoever runs the queue on the office Mini | queue files, commands, schedule and pause, Slack, Jira credentials, logs |
| [Plan template](skills/autopilot-plan/references/plan-template.md) | plan writers | the `PLAN.md` format, including the `Model:` and `Effort:` lines |
| [Project setup](skills/autopilot/references/init.md) | once per project | what `/autopilot init` installs |
| [Browser checks](skills/autopilot/references/browser.md) | projects with a UI | how a run checks the app with `agent-browser`, login state files |

All documents, including the dated notes on changes and decisions: [`docs/`](docs/README.md).
Each skill's full instructions are in `skills/<name>/SKILL.md`.

## Autopilot: tickets implemented unattended

You write the plan together with Claude in your own session; the office Mini implements it
unattended and hands you a reviewed pull request.

1. **Once per project:** `/autopilot init` sets up the test command, the hooks and the PR
   labels. Commit the result.
2. **Plan:** `/autopilot-plan WEB-1234` (a ticket key, a spec file or a topic). Claude reads
   the code and asks you twice: the shape of the work, then the package list with the run
   model and effort. It writes `PLAN.md` on a new branch.
3. **Hand over:** Claude pushes the branch and opens a draft PR with the label
   `autopilot-ready`.
4. **Run:** the office Mini looks for labelled PRs every 15 minutes, picks it up at its next
   check (two runs at a time; a third waits for a free slot) and says so on the PR and in Slack
   `#mission-control` (title and what it is about). It implements the plan test-first,
   reviews the whole branch, checks the result in a browser and marks the PR ready for
   review. At the end Slack shows what shipped and what is still open; the report is also a
   PR comment and a comment on the Jira ticket.
5. **Review and merge** like any other PR. The run never merges.

The queue can be paused (`/evelan:mission-control pause`): no check starts a run until
`resume`.

**Model and effort** are two lines in the plan. `Model: sonnet` is the default and always
runs at effort `xhigh` or `max`; `Model: opus` runs at any effort, `medium` by default. Say
them while planning ("opus, high") or change them later with
`/autopilot <session dir> opus high` (either word alone works too).

| Skill or agent | What it does |
| --- | --- |
| `/evelan:autopilot-plan` | writes the plan with you (best on Fable or Opus) |
| `/evelan:autopilot` | executes a plan unattended when the queue starts it; in your own session it only queues the plan; `/autopilot init` sets up a project |
| `/evelan:mission-control` | queue status, add, retry, stop, log, start, pause; on this machine or on the office Mini over SSH |
| `evelan:autopilot-reviewer`, `evelan:autopilot-plan-reviewer` | fresh-context reviewers the two skills call |

## All skills

Every skill also starts from plain phrases in German and English, listed in its `SKILL.md`.

### Plan and build (interactive)

| Skill | What it does |
| --- | --- |
| `/evelan:setup-workflow-skills` | once per repo: where tickets live (Jira, GitHub Issues or local files) and where domain docs go |
| `/evelan:question-me` | asks you until an idea or plan is sharp; records terms and decisions |
| `/evelan:to-spec` | turns the conversation into a spec on the tracker |
| `/evelan:to-tasks` | splits a spec into tickets with their dependencies |
| `/evelan:implement` | implements a spec or ticket test-first and ends with a code review |
| `evelan:tdd` | the test-first rules the other skills follow |
| `evelan:diagnose-bug` | finds the cause of a hard bug and ends with a regression test |
| `evelan:domain-model`, `evelan:codebase-design` | domain terms and decision records; module and interface design |
| `/evelan:improve-architecture` | finds places where the code structure can get simpler |
| `/evelan:handoff` | writes a hand-off note for a fresh session |

Adapted from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT, see
`skills/THIRD-PARTY-NOTICES.md`).

### Review and verify

| Skill | What it does |
| --- | --- |
| `evelan:code-review` | reviews a diff against the project's standards and the ticket, plus a Codex review when the Codex CLI is installed |
| `/evelan:codex-review` | a second opinion from Codex on your diff, passed on unchanged |
| `/evelan:e2e-demo` | proves a finished task in the real running system and produces a narrated video and a report |

### Codex

| Skill | What it does |
| --- | --- |
| `/evelan:codex-ask` | hands a self-contained task or question to the Codex CLI and reports its answer and changes |
| `/evelan:codex-imagegen` | generates images through the Codex CLI (gpt-image-2) |
| `/evelan:invoke-agent` | works with Codex or another Claude model in a fixed mode: agree on a proposal, compare blind answers, debug, write tests from the spec, plan; checks what comes back |

### Everyday helpers

| Skill | What it does |
| --- | --- |
| `/evelan:update-dependencies` | updates npm packages, researches breaking changes of major updates, pins exact versions |
| `/evelan:preview` | switches to the `preview` branch, pulls, and offers to delete the branch you left |
| `/evelan:port-from-repo` | copies a component or feature from another repo, exactly or restyled |
| `/evelan:slim-claude-md` | shrinks a project's `CLAUDE.md` to a short core plus rules that load per path |
| `/evelan:make-artifacts-private` | makes your public claude.ai artifacts that have not changed in N days private (`/evelan:make-artifacts-private 10`): confirms the list, clicks the Share panel in your own Chrome through Claude in Chrome, and checks each result with the artifacts server |
| `/evelan:delete-old-artifacts` | permanently deletes your claude.ai artifacts that have not changed in N days, all of them or only private, shared or public ones (`/evelan:delete-old-artifacts 90 private`): confirms the list, deletes through the artifacts server, re-checks each one before and after |

### Video

| Skill | What it does |
| --- | --- |
| `/evelan:make-video` | makes a video with HyperFrames from a plain description, for designers too: checks the setup, asks for the brief, offers three storylines, builds the one you pick and hands over the preview; a voiceover (local Kokoro or Gemini) or a Figma import only when you ask |

## Helper scripts

The scripts in `bin/` are on the PATH once the plugin is installed. They are Python 3
(standard library only) and need Python 3.9 or newer: on macOS the system `python3`, on
Windows (with Git for Windows installed) a Python from python.org or the Microsoft Store,
found as `python3` or `python`. The autopilot hooks need `jq` (`brew install jq`, Windows:
`winget install jqlang.jq`). Every pull request runs the test suites on Ubuntu, a release is
preceded by a manual run on macOS, Ubuntu and Windows (GitHub Actions, Git Bash on Windows);
`mission-control` runs on macOS only.

A hook that fails on Windows with `\r: command not found` was checked out with CRLF line
endings: update the plugin; if that does not help, delete its folder under
`~/.claude/plugins/cache/evelan-plugins` and install it again.

| Script | What it does |
| --- | --- |
| `mission-control` | the queue runner: starts, watches and restarts autopilot runs one after another |
| `jira` | ticket start, comment and view for the runner; `jira setup` once per queue machine |
| `autopilot-hooks` | checks or installs the autopilot hooks in a project; the runner calls it before every run |
| `autopilot-usage` | where the tokens of one session went, per agent |
| `autopilot-watchdog` | the progress check the runner uses to spot a stalled run |
| `codex-cli`, `codex-model` | finds the local Codex CLI; turns a model name into a valid Codex model id |
| `codex-snapshot`, `codex-image-copy` | shows what a Codex run changed; copies an image Codex generated |
| `git-default-branch` | prints a repository's default branch |
| `plugin-lint` | consistency checks for this plugin |

## Working on this plugin

Structure and rules: [`CLAUDE.md`](CLAUDE.md). To try a local checkout:
`claude --plugin-dir /path/to/claude-code-plugins`. Before a release: `bin/plugin-lint`,
every `bin/*.test.sh` and `skills/autopilot/hooks/*.test.sh`, `claude plugin validate .`,
and the version bump in `.claude-plugin/plugin.json`.

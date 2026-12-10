# marketingtrust: notes for AI assistants

marketingtrust is a codename; the name may change.

## How to work with Ryan

Ryan's working rules live in his account-wide file, `~/.claude/CLAUDE.md`, which Claude reads in every project. Rules that apply only to this repo go here.

## To-do check

- `TODO.md` holds active tasks only. `DONE.md` is the dated log of finished tasks.
- At the start of every chat, check `git status` and `git log` for changes Ryan made by hand, and compare `TODO.md` with the repo.
- Move each finished item from `TODO.md` to the top of `DONE.md`, with the date it was finished.
- Add new tasks to `TODO.md` only when Ryan asks.

## What it is

<!-- Left empty for now. -->

## Where things are

- `TODO.md`, `DONE.md`: active tasks and the dated log of finished ones.
- `notes.md`: Ryan's decisions and the reasons for them.
- `docs/research/`: market research reports.
- `.claude/agents/`: helper agents (market researcher, interview analyst, compliance checker).
- `.claude/skills/`: repeatable recipes (prepare an owner interview).

## Decisions still open

<!-- Nothing decided yet. -->

## Conventions

- Never commit `.env` files or other secrets.
- No AI attribution (Co-Authored-By or similar) in commits or pull requests.
- `main` is protected (a pull request is required), so `TODO.md` and `DONE.md` changes ride along in the current feature branch instead of going straight to `main`.

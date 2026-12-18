# Project rules for Claude

## What this is

This is the GitHub profile repository for the user `SeppPenner`. Its `README.md` is what shows on the
profile page: a short intro, a contribution snake animation, badges and GitHub statistics. There is
no application and no build step. The default branch is `main`.

- `README.md`: the profile page content.
- `.github/workflows/`: a scheduled GitHub Action that regenerates the contribution snake SVG and
  pushes it to the `output` branch.
- `License.txt`: the license.

## Editing it

- Edit `README.md` for profile changes.
- **Do not touch the `output` branch.** It is generated and force updated by the Action, it holds the
  snake SVGs, not source. Never commit to it by hand.
- The Action runs on a schedule and on push to `main`. Leave the workflow in place unless the task is
  specifically about it.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Comments in any file are **English**, regardless of the language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages nor documentation. Use a regular
  hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`.

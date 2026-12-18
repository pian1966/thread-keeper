# Thread Keeper

Keeps track of many build jobs running at once on one project: which prompts depend on which, what is running, what is waiting and for what, what needs the owner, and which pull requests must **not** be merged yet.

It is separate from the app it tracks. Today it tracks **Church & Trellis** (`pian1966/church-hub`). To track another project, change `project` and `repo` in `threads.json`.

## The four parts

| Part | Where | What it does |
|---|---|---|
| **Dashboard** | `index.html` (this repo's website) | Shows Needs you, Do not merge, Ready to merge, Ready to start, Waiting (with what each waits for), Check and Done, plus a family tree of what unlocks what, and the rules queue. Pull request states are read live from GitHub each time it opens, and again whenever you tap **Update now**. |
| **Tracker list** | `threads.json` | One entry per job (including a `plain` field: what the job does, in simple English, shown under each tile's "What does this do?" button): its thread name, model and effort, prompt, branch, PR, what it needs first, what it must not run beside, and whether the Architect reads it before merge. |
| **Merge gate** | `gate/` (copied into church-hub) | A GitHub check called **Thread gate**. It turns a PR title red ("🔴 DO NOT MERGE – … |") and locks Merge while the Architect's read is still needed or a PR it depends on isn't merged. It turns green by itself when that's done. |
| **Updater** | a scheduled Claude task (`UPDATER-PROMPT.md`) | Every two hours it reads the new prompts and status docs in the Claude project and the pull requests in GitHub, updates `threads.json`, and sends a phone push when something finishes, becomes ready to merge, or must not be merged. |

## Why a scheduled Claude task?

Only Claude can read a Claude project's prompts; there's no outside way in. And nothing outside Claude can rename a Claude chat, so the red warning goes on the **pull request title**, where merging happens.

## How jobs get into the tree

Every prompt starts with a **card** (see `PROMPT-CARD.md`). The session that runs the prompt copies three lines into its pull request (`Thread`, `Depends on`, `Architect read`), and the gate does the rest.

## Approving a PR after the Architect's read

On the PR page, add the label **architect-approved**, or comment **/architect-ok** from the owner's account.

# The prompt card

Every prompt written for a build step starts with a **card**: a few lines that tell Thread Keeper where the job sits in the family tree. The chat that writes the prompt adds the card. The session that runs the prompt copies the PR lines into its pull request.

## 1. At the top of every prompt (in the Claude project)

```
Step 3b (find-group-opus): Find a Midweek Group, rules and data. Run at Claude Opus 5.5, effort medium.

Thread: find-group-opus
Parent: members-see-more-opus
Needs first: members-see-more-opus
Not at the same time as: teams-build
Branch: find-midweek-group-opus
Architect read before merge: yes
Rules queue: 2
```

| Line | What it means |
|---|---|
| **Thread** | The job's short name (lowercase, dashes). It never changes and is unique. |
| **Parent** | The bigger job this step belongs to (optional). |
| **Needs first** | The jobs that must be **finished (merged)** before this one can start. Separate them with commas. |
| **Not at the same time as** | Jobs that touch the same files. They can run in either order, just not together. |
| **Branch** | The branch name the session must use. |
| **Architect read before merge** | `yes` for anything touching who-sees-what or the security rules. |
| **Rules queue** | This job's position in the queue, if it changes `firestore.rules`. |

## 2. Lines the session puts in its pull request description

Every prompt ends with this instruction, filled in:

> When you open the pull request, put these lines at the end of its description, exactly:
>
> ```
> Thread: find-group-opus
> Depends on: #578
> Architect read: needed
> ```
>
> Leave out `Depends on` if nothing it needs is still an open pull request. Write `Architect read: not needed` when the card says no.

These three lines drive the **merge gate** in church-hub:

- `Architect read: needed` turns the title red ("🔴 DO NOT MERGE – Architect read needed | …") and locks Merge. It stays locked until the owner approves (see below).
- `Depends on: #578` keeps the PR red and locked until PR 578 is merged. The gate then turns it green by itself.
- The label `do-not-merge` locks it for any other reason.

## 3. Approving after the Architect's read

When the Architect (Fable) says it may merge, do **either** of these on the pull request page:

- add the label **architect-approved**, or
- write a comment that says **/architect-ok** (only works from the owner's account, pian1966).

The red goes away within a minute and Merge unlocks (if the other checks are green).

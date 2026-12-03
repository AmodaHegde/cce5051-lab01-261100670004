# Lab 01 · Advanced Git: Summary

<!--
How to fill this in
- Replace every TODO. `./scripts/check.sh summary` lists any you missed.
- Paste REAL output from your terminal inside ```text blocks. Trim long output, but don't edit it.
- "What happened and why" must be in your own words: 2–5 sentences that explain, not describe.
-->

- **Name:** AMODA HEGDE
- **ID:** 261100670004
- **Repository:** https://github.com/AmodaHegde/cce5051-lab01-261100670004  <!-- e.g. https://github.com/<user>/cce5051-lab01-<id> -->
- **Final commit:** TODO  <!-- `git log -1 --format=%H` of your last commit -->
- **Git version:** 2.43.0  <!-- `git --version` on the lab machine -->

---

## Exercise 1 · Anatomy of a conflict

**Conflicted `team.md` (with diff3 markers):**

```text
amoda@DESKTOP-FOFD0QH:~/cce5051-lab01-sandbox/ex01-handmade$ git lg
*   ae8cc59 (HEAD -> main) Merge branch 'feature/lead'
|\
| * ec86aa9 (feature/lead) Set lead to Asha
* | 3c3b090 Set lead to Ravi
|/
* e8470e8 Add team file
amoda@DESKTOP-FOFD0QH:~/cce5051-lab01-sandbox/ex01-handmade$ cd $LAB && ./scripts/check.sh ex01
== ex01 · hand-made merge conflict
  [PASS] main has a merge commit where both sides changed the same file
  [PASS] no conflict markers left on main
  [PASS] no merge in progress and working tree clean

Result: 3 passed, 0 failed  (git 2.43.0)
amoda@DESKTOP-FOFD0QH:~/cce5051-lab01-261100670004$
```

**What base / ours / theirs represented here:** Base represents the main before Ravi was mentioned as lead. Ours is the main after Ravi is mentioned as lead. Theirs represents after Asha is mentioned as lead.

**What `git merge --abort` restored and why it was safe:** git merge --abort takes back head to the state before merge was initiated and conflict came up.

## Exercise 2 · Multi-file conflicts

**The `inventory.py` conflict as Git showed it:**

```text
TODO
```

**My final `total_value`:**

```python
106.2
```

**Why side-picking would have been wrong for `config.ini`:** There are 2 different modes of calculation here, discarding tax/discount does not give a proper calculation.

**`git lg` after the merge and `./scripts/check.sh ex02`:**

```text
amoda@DESKTOP-FOFD0QH:~/cce5051-lab01-sandbox/ex02-multi-conflict$ git lg
*   1f67492 (HEAD -> main) Merge branch 'feature/tax'
|\
| * a1b1c94 (feature/tax) Add sales tax support
* | 7991d1f Add percentage discount support
|/
* 4920ff2 Initial inventory module
```

## Exercise 3 · Rebase with repeated conflicts

**Where the rebase stopped, and why commit B didn't:** TODO

**What *ours* / *theirs* meant at stop 1:** TODO

**`git range-diff main ORIG_HEAD HEAD`:**

```text
TODO
```

**Meaning of the `=` and `!` lines:** TODO

## Exercise 4 · Reset vs revert

| Mode | What it did in this exercise |
|---|---|
| `--soft` | Undo last commit and Retains staging |
| `--mixed` | Unstages |
| `--hard` | Resets stage |

**Why the bug fix had to be a revert:** creates a new commit that reverses the changes introduced by the mentioned commit.

**Final `git lg`:**

```text
amoda@DESKTOP-FOFD0QH:~/cce5051-lab01-sandbox/ex04-undo$ git lg
* 10dc23d (HEAD -> main, origin/main) Revert "Introduce shouting bug"
* e5e9730 Add config loader
* 39ac264 Add docs
* a160696 Introduce shouting bug
* 875544b Add farewell module
* 3fa09cd Add greeting module
```

## Exercise 5 · Disaster recovery with reflog

**The reflog I used (lines I relied on marked with `<==`):**

```text
git reflog
```

**Recovery commands:**

```bash
git reset --hard HEAD@{1}
git branch experiment 253625e
```

**Why the deleted branch was still recoverable:** We were able to recover the position of the head and the hash of the position where it was. Thus we could use git reflog to view history and go to that position in histiry.

**One loss the reflog cannot recover:** uncommited changes

## Exercise 6 · Interactive rebase

**Part A: the todo list I used:**

```text
TODO
```

**Before / after `git log --oneline main..` and the tree ids:**

```text
TODO
```

**Why equal tree ids matter:** TODO

**Part B: reflog line and command used:** TODO

**When I'd use `squash` instead of `fixup`:** TODO

## Exercise 7 · `rebase --onto` & `--force-with-lease`

**`git lg` before and after `--onto`:**

```text
TODO
```

**The `--force-with-lease` rejection message:**

```text
TODO
```

**What `--force` would have destroyed:** TODO

## Exercise 8 · Merge vs rebase strategies

**Graph of try-noff / try-squash / try-ff:**

```text
TODO
```

| Strategy | History shape | Keeps individual commits? | Easy to revert a whole feature? |
|---|---|---|---|
| Merge commit (`--no-ff`) | TODO | TODO | TODO |
| Rebase + fast-forward | TODO | TODO | TODO |
| Squash | TODO | TODO | TODO |

## Exercise 9 · Capstone: worktrees & parallel agents

**`git worktree list` with all four worktrees, and the "already used by worktree" error:**

```text
TODO
```

**Strategy I chose to integrate the agents' work, and why:** TODO

**Billing's wrong base: what goes wrong and how I fixed it:** TODO

**Final `git lg` of main:**

```text
TODO
```

## Evidence tasks

- **E1 merge commit (hash):** TODO
- **E2 pull request URL and merge button used:** TODO

**`./scripts/check.sh all` and `./scripts/check.sh evidence`:**

```text
TODO
```

---

## Discussion questions

**D1. Merge vs rebase.** A team of 6 developers ships a service several times a week. Which
integration strategy would you recommend for feature branches, and why? What does the team give
up with your choice?

TODO

**D2. The golden rule.** State the golden rule of rebasing in your own words. Describe one
situation where breaking it is acceptable, and what the team must do to make it safe.

TODO

**D3. `--force-with-lease`.** Explain exactly what the "lease" checks, and describe a situation
where even `--force-with-lease` can overwrite a colleague's work.

TODO

**D4. Worktrees and AI agents.** You are running three AI coding agents in parallel on one
repository. Why are worktrees a better fit than three clones? What new risk do they introduce,
and how would you manage it?

TODO

**D5. Recovery.** A teammate says *"I ran `git reset --hard` and lost a day's work"*. What
questions do you ask first, and what will you try, in order?

TODO

---

## Declaration

- **AI assistance used:** <yes/no>  <!-- replace with yes or no -->
- **If yes, which tool and for what:** TODO  <!-- write "n/a" if no -->

I confirm that all command output above was produced in my own terminal, and the explanations are
my own.

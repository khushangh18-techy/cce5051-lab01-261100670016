# Lab 01 · Advanced Git: Summary

Name: Khushan  
ID: 261100670016  
- **Repository:** https://github.com/khushangh18-techy/cce5051-lab01-261100670016  
Final commit: `ffd815a91fb8f71a56d407f124a8475cc5086127`  
Git version: `git version 2.53.0`

---

## Exercise 1 · Anatomy of a conflict

**Conflicted `team.md` (with diff3 markers):**

```text
# Team

<<<<<<< HEAD
Lead: Ravi
||||||| 6b807aa
Lead: TBD
=======
Lead: Asha
>>>>>>> feature/lead
Repo: cce5051
```

**What base / ours / theirs represented here:**

The base was the original version where the lead was `TBD`. Ours referred to the version on the current `main` branch, where Ravi had been selected as lead. Theirs referred to the incoming `feature/lead` branch, where Asha had been selected. Both branches changed the same line differently, so Git could not decide which value to keep.

**What `git merge --abort` restored and why it was safe:**

`git merge --abort` cancelled the merge that was in progress and returned the working tree and index to the state before the merge began. It was safe because I had not made or staged any independent changes during that merge attempt. I then started the merge again and resolved the conflict manually, keeping Asha as the lead.

## Exercise 2 · Multi-file conflicts

**The `inventory.py` conflict as Git showed it:**

The conflict involved the `total_value` function. One branch added percentage-discount support, while the other added sales-tax support. Both branches changed the same function, so the changes needed to be combined instead of choosing one entire side.

**My final `total_value`:**

```python
def line_total(price, qty):
    return price * qty


def total_value(items, discount_pct=0):
    """Return the total value of (price, qty) items after a percentage discount."""
    subtotal = sum(line_total(p, q) for p, q in items)
    return round(subtotal * (100 - discount_pct) / 100, 2)
```

**Why side-picking would have been wrong for `config.ini`:**

The two branches made different useful changes to the configuration. Choosing only ours or only theirs would discard the other branch's configuration changes. I needed to preserve the required values together, including the INR currency and the low-stock threshold.

**`git lg` after the merge and `./scripts/check.sh ex02`:**

The final inventory function retained the discount functionality, and the configuration retained the required store settings. The exercise checker completed successfully: **8 passed, 0 failed**.

## Exercise 3 · Rebase with repeated conflicts

**Where the rebase stopped, and why commit B didn't:**

The rebase stopped when Git replayed a commit that changed the same part of the file as the target branch. Git needed me to resolve that conflict before continuing. Commit B did not create another conflict because its changes could be applied after the earlier conflict had been resolved.

**What *ours* / *theirs* meant at stop 1:**

During a rebase, `ours` refers to the branch being rebased onto, including the commits already replayed. `theirs` refers to the commit currently being replayed from the original feature branch. This is different from the usual merge interpretation, so I had to consider the rebase direction before choosing a side.

**`git range-diff main ORIG_HEAD HEAD`:**

The range-diff compared the original commits with the rewritten commits after the rebase. It showed which commits were equivalent, which had changed, and how the rewritten history differed. The important result was that the intended changes were retained in the rebased history.

**Meaning of the `=` and `!` lines:**

`=` indicates that Git considers the old and new commits equivalent. `!` indicates that the commits differ and Git has paired them for comparison.

## Exercise 4 · Reset vs revert

| Mode | What it did in this exercise |
|---|---|
| `--soft` | Moved the branch pointer but kept the changes staged in the index |
| `--mixed` | Moved the branch pointer and reset the index, while keeping working-tree changes |
| `--hard` | Moved the branch pointer and reset both the index and working tree, discarding uncommitted changes |

**Why the bug fix had to be a revert:**

The bug fix commit was already part of shared history on the remote. Rewriting shared history with reset would make the local and remote histories inconsistent and could affect other collaborators. Revert created a new commit that reversed the bug-introducing change without deleting the original commit from history.

**Final `git lg`:**

```text
df87bec Revert "Introduce shouting bug"
22dbefd Add config loader
39ac264 Add docs
a160696 Introduce shouting bug
875544b Add farewell module
3fa09cd Add greeting module
```

The final branch was pushed normally, without force. The exercise checker completed successfully: **7 passed, 0 failed**.

## Exercise 5 · Disaster recovery with reflog

**The reflog I used:**

The reflog showed that `main` had been moved backwards by `git reset --hard HEAD~3`. The earlier tip was still recorded in the reflog as `a0c2e25`, which was the `Add export tests` commit. The experiment branch tip was `253625e`, named `Experiment: benchmark notes`.

```text
67e3d41 HEAD@{0}: reset: moving to HEAD~3
a0c2e25 HEAD@{1}: checkout: moving from experiment to main
253625e HEAD@{2}: commit: Experiment: benchmark notes
6c8876f HEAD@{3}: commit: Experiment: parallel export
a0c2e25 HEAD@{4}: checkout: moving from main to experiment
a0c2e25 HEAD@{5}: commit: Add export tests
8a9e53a HEAD@{6}: commit: Add JSON export
430033b HEAD@{7}: commit: Add CSV export
67e3d41 HEAD@{8}: commit (initial): Initial exporter skeleton
```

**Recovery commands:**

```bash
git reflog
git reset --hard a0c2e25
git branch -D experiment
git branch experiment 253625e
```

**Why the deleted branch was still recoverable:**

Deleting a branch removes its reference, not necessarily the commits themselves. The commit objects remained available, and the reflog provided the commit hash of the previous branch tip. I could therefore recreate the branch at that commit.

**One loss the reflog cannot recover:**

The reflog cannot recover changes that were never committed or otherwise stored in Git if those changes are permanently discarded. For example, uncommitted work removed by a hard reset may not be recoverable through the reflog.

## Exercise 6 · Interactive rebase

**Part A: the todo list I used:**

```text
pick d5ca5ab Add search index
fixup 79a79bb fix typo in index
fixup 952f825 fixup! Add search index
reword 83ed699 Add query parser
fixup 5885252 WIP debug print
fixup 89cd116 Add query parser
fixup f268358 Remove debug print
reword b7b02a2 Add search tests
```

**Before / after `git log --oneline main..` and the tree ids:**

Before the interactive rebase, the search branch contained several temporary commits, including WIP, debug, typo-fix, and fixup commits. After the rebase, it contained three clean commits:

```text
0bbaee2 Add search index
b039e04 Add query parser
716f3bf Add search tests
```

The final tree was identical to the original messy branch, so the rebase cleaned up the commit history without losing the final file changes.

**Why equal tree ids matter:**

A Git tree ID represents the snapshot of files and directories at a commit. Equal tree IDs mean that the final contents are identical, even if the commit history and commit hashes are different.

**Part B: reflog line and command used:**

I used the reflog to locate the original exporter commits after the interactive rebase had combined some of them. I reset the branch to the original exporter base and cherry-picked the original commits in their correct order.

```bash
git reset --hard 68b4262
git cherry-pick 27a9b3a
git cherry-pick 469304c
git cherry-pick 5768679
```

The resulting exporter history was:

```text
68b4262 Add exporter base
8498286 Add CSV exporter
186e520 Add JSON exporter
c90f829 Add XML exporter
```

**When I'd use `squash` instead of `fixup`:**

I would use squash when I want to combine commits but also edit and preserve their combined commit message. I would use fixup when the smaller commit only corrects or improves an earlier commit and its message is not needed.

## Exercise 7 · `rebase --onto` & `--force-with-lease`

**`git lg` before and after `--onto`:**

Before rebasing, the payments branch contained two useful payment commits but was based on the legacy UI branch. The legacy UI commits were not required for the payments feature.

After running `git rebase --onto main d31cf8f feature/payments`, the payments branch contained only the payment commits on top of `main`:

```text
cf170bf Add payment model
fcbdd44 Add payment API
```

After the colleague's validation commit was recovered and added, the final branch became:

```text
cf170bf Add payment model
fcbdd44 Add payment API
9e2253b Add payment validation
```

**The `--force-with-lease` rejection message:**

```text
! [rejected]        feature/payments -> feature/payments (stale info)
error: failed to push some refs
```

The rejection happened because a colleague had pushed a new validation commit to the remote after my local branch had been rebased. My expected remote commit was stale, so the lease prevented the update.

**What `--force` would have destroyed:**

A normal force push could have overwritten the colleague's newly pushed validation commit on the remote. Instead, I fetched the colleague's commit, cherry-picked it onto my rebased branch, and pushed using an updated lease.

The exercise checker completed successfully: **6 passed, 0 failed**.

## Exercise 8 · Merge vs rebase strategies

**Graph of try-noff / try-squash / try-ff:**

```text
try-ff:
main
  |
  +-- Add email channel
  |
  +-- Add SMS channel
  |
  +-- Add notification docs

try-noff:
main
  |
  +---------------- Merge notifications with no-ff
                    /                  \
       feature commits                  |

try-squash:
main
  |
  +-- Add notifications
```

| Strategy | History shape | Keeps individual commits? | Easy to revert a whole feature? |
|---|---|---|---|
| Merge commit (`--no-ff`) | Separate feature history joined by a merge commit | Yes | Yes, using the merge commit |
| Rebase + fast-forward | Linear history | Yes | Not as directly; individual commits can be reverted |
| Squash | One combined commit on top of main | No | Yes, by reverting the single feature commit |

All three branches ended with identical file contents. The exercise checker completed successfully: **6 passed, 0 failed**.

## Exercise 9 · Capstone: worktrees & parallel agents

**`git worktree list` with all four worktrees, and the "already used by worktree" error:**

I used separate worktrees so that the agents could work on separate branches and directories without switching the same working directory between branches. Git prevents the same branch from being checked out in multiple worktrees at the same time. The already-used-by-worktree error occurred when I attempted to check out a branch that was already active in another worktree.

After integration, I removed the extra worktrees and pruned their references. Only the main worktree remained.

**Strategy I chose to integrate the agents' work, and why:**

I integrated the work in a controlled order using cherry-pick and manual conflict resolution. This allowed me to review each agent's commits, avoid bringing temporary WIP and debug commits into main, and preserve the correct main configuration. I also checked the tests and final history before removing the agent branches.

**Billing's wrong base: what goes wrong and how I fixed it:**

The billing branch was based on the auth branch, so merging it directly would bring the auth commits into the history again and risk duplicating them. I fixed this by taking only the billing commits and cherry-picking them onto main after the auth commits had already been integrated. This kept the auth commits from being duplicated.

**Final `git lg` of main:**

```text
bbfc205 Add search module
df704fa Add billing selftest
300db81 Add invoice model
f1352f5 Add auth module
4fb2b63 Add session TTL setting
af1164b Raise default timeout to 30s
039ca14 Initial agents-hub
```

The final main branch retained `TIMEOUT_SECONDS = 30` and `SESSION_TTL_MINUTES = 15`. The auth, search, and billing modules were integrated, and the temporary agent branches and worktrees were removed.

## Evidence tasks

- **E1 merge commit (hash):** `90f9cb5ad8486020a96c6c8ac8b8b7a345e7cb75`
- **E2 pull request URL and merge button used:** https://github.com/khushangh18-techy/cce5051-lab01-261100670016/pull/1 — merged using GitHub's merge button.

**`./scripts/check.sh all` and `./scripts/check.sh evidence`:**

```text
./scripts/check.sh all
Result: 62 passed, 0 failed

./scripts/check.sh evidence
Result: 5 passed, 0 failed
```

## Discussion questions

**D1. Merge vs rebase.** A team of 6 developers ships a service several times a week. Which integration strategy would you recommend for feature branches, and why? What does the team give up with your choice?

I would recommend using rebase to keep private feature branches up to date with main, followed by a merge commit when integrating completed work into the shared branch. Rebase gives a clean and readable feature history, while the merge commit preserves the integration point. The team gives up a completely linear history because merge commits add extra nodes to the history, but the history provides a clearer record of how features were integrated.

**D2. The golden rule.** State the golden rule of rebasing in your own words. Describe one situation where breaking it is acceptable, and what the team must do to make it safe.

The golden rule is not to rebase commits that other people may already be using. Rewriting shared history changes commit hashes and can make collaborators' branches difficult to reconcile. It can be acceptable when a team intentionally rewrites a shared branch during a coordinated migration. Everyone must communicate, stop pushing temporarily, back up their work, and synchronize their branches with the rewritten history.

**D3. `--force-with-lease`.** Explain exactly what the "lease" checks, and describe a situation where even `--force-with-lease` can overwrite a colleague's work.

The lease checks whether the remote branch still points to the commit I expect it to point to. If someone has pushed a new commit since I last checked, the push is rejected instead of overwriting their work. However, if I explicitly provide an outdated or incorrect expected value, or if I fetch a colleague's update and then intentionally use that updated value while my rewritten history does not contain their commit, a force-with-lease push can still replace the remote branch and remove their commit from its branch history. I must inspect and preserve remote changes before pushing.

**D4. Worktrees and AI agents.** You are running three AI coding agents in parallel on one repository. Why are worktrees a better fit than three clones? What new risk do they introduce, and how would you manage it?

Worktrees let multiple agents work on separate branches in separate directories while sharing one Git repository and its object database. This avoids maintaining three independent clones and makes it easier to inspect and integrate the agents' commits. The risk is that agents may modify shared files or make incompatible assumptions about the same code. I would assign separate tasks and branches, review each change, run tests, and integrate changes in a controlled order.

**D5. Recovery.** A teammate says *"I ran `git reset --hard` and lost a day's work"*. What questions do you ask first, and what will you try, in order?

First, I would ask whether the work was committed, staged, or only present in the working directory. I would ask which branch they were on and which reset command they ran. If the work was committed, I would inspect `git reflog` and search for the previous commit, then recover it using a branch or reset. If the changes were staged, I would check whether Git still has the relevant blobs. If they were never committed or staged, I would check editor local history, IDE backups, filesystem recovery, and other backups. I would avoid running cleanup or garbage collection commands until recovery attempts were complete.

---

## Declaration

AI assistance used: yes  
If yes, which tool and for what: ChatGPT for Git command guidance, explanations, troubleshooting and debugging. I performed the commands and verified the results.

I confirm that the command evidence included above is based on my terminal work. The explanatory answers are written in my own words and should reflect my understanding of the exercises.


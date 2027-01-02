# version-control (VC)
- VC1 WHEN a folder first goes under version control or gains new folders -> add .gitignore entries for secrets, credentials, large, generated and the user's scratch files, then confirm `git status` lists none. Why: history keeps whatever is committed.
- VC2 WHEN you bump the version -> add the changelog entry in the same commit. Why: version and notes then cannot disagree.
  Check: the entry follows agents/docs/skills/release-notes.md; `bin/notes-check` has to pass it at each commit (unfinished: `wip:`), and a judge too at a landing (`bin/land`) and on a release page.
- VC3 WHEN you edit a working tool that is not under version control -> copy it first (`cp <tool> <tool>.bak`). Why: you can return to the working version.
- VC4 WHEN a session starts in a fork (your copy of another repository, its upstream) -> run the Check for every upstream; if it fails, sync now, updating the synced-up-to commit in agent/STATUS.md only once merged. Why: a stale fork piles up conflicts.
  Check: `git fetch upstream`, then `git rev-list --count <synced commit>..upstream/<branch>` prints 0.
- VC5 WHEN you sync a fork -> cherry-pick the upstream commits in order (`git cherry-pick -x <commit>`) onto a dedicated sync branch. Why: small ordered picks give clear conflicts.
- VC6 WHEN you use the hosting command-line tool in a fork -> name the repository on every call (`gh -R <owner>/<repo> …`). Why: the default may resolve to the upstream.
- VC7 WHEN you set up a repository -> switch the commit gate on (`bin/gate`; `bin/new-project` does it). Why: it enforces what notes only ask.
  Not when: adopting a project (ask first, AD7) or it has hooks of its own.
  Check: `bin/route-gate` refuses a command that skips them (`--no-verify`, `-c core.hooksPath=`) or switches them off (`git config core.hooksPath /dev/null`).
- VC8 WHEN you replay local commits onto an upstream that may have squash-merged them -> first test whether the upstream already holds them all, and if so reset to the upstream instead of rebasing. Why: a squash-merge makes the original commits clash with their own merged copy.
  Check: `git merge-tree --write-tree @{u} HEAD` prints the same tree as `git rev-parse @{u}^{tree}`.
- VC9 WHEN your tool fast-forwards a repository with submodules -> move each submodule that was at the old recorded commit to the new one (fetch if missing, fast-forward its branch); leave one with changes and report it. Why: `merge --ff-only` leaves submodules behind the recorded commit.

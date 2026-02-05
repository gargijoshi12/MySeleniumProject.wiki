Git is a distributed version control system

## Core Principles
Distributed System: Every developer has a full copy of the repository's history locally, not just the latest files.
Snapshots, Not Differences: Git records what all files look like at a specific moment rather than just a list of file changes.
Integrity: Every file and commit is checksummed using a SHA-1 hash, making it impossible to change contents without Git knowing. 

Create New Repo: git init
Clone Existing Repo: git clone <url>
Safe Revert: Use git revert <commit-id>
Hard Reset: Use git reset --hard <commit-id>

A merge conflict occurs when Git cannot automatically combine changes, usually because two people edited the same line in a file.

git stash acts like a "pause" button for your code. It temporarily shelves your uncommitted changes (both staged and unstaged) in a local stack, giving you a clean working directory. 
Bring Changes Back:
Pop: Use git stash pop to apply the latest changes and delete them from the stash list.
Apply: Use git stash apply to apply the changes but keep them in the stash (useful for applying the same changes to multiple branches). 


Git rebase is a command used to change the base of a branch. It effectively moves the starting point of a branch to a different commit, typically onto the tip of another branch

git commit saves repository changes on local but not remote repository. Contrarily, Git push then updates your git commit changes and sends it to remote repository.

## Branching & History Inspection
Create: Use git branch <name> to create a new pointer in history. Switch to it using git checkout <name> (or git switch <name>).
Merge: Use git merge <branch-name> to combine history. This usually creates a merge commit unless a "fast-forward" (simple pointer move) is possible.
Blame: Use git blame <file> to see exactly who last modified each line, including the commit hash and timestamp. This is essential for tracing the origin of bugs or design decisions. 

2. Fetch, Reset, & Rebase
Fetch: Use git fetch to download objects and refs from a remote repository without changing your local working files. It is a "safe" way to see what others have done before integrating.
Reset: Moves your current branch pointer to a specific commit.
--soft: Keeps your changes staged.
--hard: Discards all local changes to match that commit exactly.
Rebase: Reapplies your local commits on top of another base (like main). It creates a linear history by rewriting commits, but should never be used on shared public branches. 
3. Cherry-Picking
Cherry-Picking: Use git cherry-pick <commit-hash> to apply the changes from one specific commit onto your current branch.
Use Cases: Perfect for "backporting" a bug fix from a development branch to a production branch 

##1. Submodules
Git submodules allow you to keep one Git repository as a subdirectory of another. This is ideal for including shared libraries or external dependencies while keeping their version histories separate. 
Key Behavior: A submodule is not a copy of the code; it is a pointer to a specific commit in the external repository.

https://www.youtube.com/watch?v=8Z4Cmhji_FQ

Essential Commands:
Add: git submodule add <url> creates a .gitmodules file to track the mapping.
Clone: Use git clone --recurse-submodules to download the main project and all its submodules at once.
Update: If you've already cloned, use git submodule update --init --recursive to populate the submodule directories.
Sync: git submodule update --remote fetches the latest changes from the submodule's origin. 

2. Garbage Collector (git gc)
The [Git Garbage Collector](https://www.atlassian.com/git/tutorials/git-gc) is a maintenance tool that cleans up unnecessary files and optimizes your local repository. 
Function: It compresses file revisions into "packs" to save disk space and removes "unreachable" objects—commits or files that are no longer part of any branch or tag.
Automation: Git runs git gc --auto implicitly after commands like git pull, merge, or commit if it detects too many loose objects.
Manual Clean: Run git gc --aggressive to force a deep optimization, though this is slower and typically only needed after massive repository changes. 
3. Prune
git prune is a sub-utility often triggered by git gc to specifically delete unreachable or "orphaned" Git objects. 
Object Pruning: It removes loose objects that cannot be accessed through any branch or tag ref.
Fetch Pruning: A common real-world use is git fetch --prune. This removes local "remote-tracking" branches (like origin/feature-old) if that branch has been deleted on the server.
Safety: By default, [git prune](https://www.atlassian.com/git/tutorials/git-prune) usually won't delete objects younger than two weeks to prevent data loss during active operations.

**Merging, Conflicts and Rebasing**

git merge <branchname> merge branchname to current branch. Found no conflicts
git rebase <branchname> applies commits on top of another base tip

A fast-forward happens when your branch has not diverged from the branch you’re merging into. Git can simply move the branch pointer forward without creating a merge commit.

git merge
Combines the histories of two branches.
Preserves the original commit structure (branching is visible).

git rebase
Moves the commits of your branch onto the tip of another branch.
Creates a linear history by rewriting commits.

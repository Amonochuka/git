**Tagging**

git tag v1             # latest commit
git tag v1-beta HEAD~1 # previous commit
git tag #list to list all tags created

** Reverting Changes**

Undo changes before staging:
git restore hello.sh

Undo staged changes:
git restore --staged hello.sh
This removed it from the staging area, but the working directory change remains.

So right now: -- git status
Staging area → clean 
Working tree → still has unwanted comment
Working Directory is what you see & edit
Staging Area is  what Git is going to commit next

Undo committed changes (but keep history):
git revert HEAD

git tag oops HEAD~1 # Create a tag called oops that points to the previous commit, which contains the unwanted comment
git tag
The working directory is where you change files; the staging area is where you choose which changes become a commit

git reset --hard v1-- moves head back to v1, removes all commits after v1,Makes your working directory match v1
git status
git tag -d oops // delete tag called oops, commit is referenced by the tag.
git reflog expire --expire=now --all // expire reflogs
git gc --prune=now // garbage collection
git log --oneline --decorate --all// verify success

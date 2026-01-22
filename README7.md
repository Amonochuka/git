**Create bare repo:**

A bare repository is a Git repository without a working tree — it contains only the .git directory (the Git history, branches, tags, etc.).

Why it’s needed:
Used as a central/shared repository where multiple developers can push and pull changes.
You cannot edit files directly in a bare repository. It’s meant for collaboration, not development.

git clone --bare hello hello.git

Add as remote to original repo:
git remote add sharedrepo ../hello.git
git push sharedrepo master

Pull changes from shared repository into cloned_hello:
git pull ../hello.git master

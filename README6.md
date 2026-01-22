**Local and remote repositories**

Clone the Repository;
git clone hello cloned_hello

Show the Commit Logs of the Cloned Repository;
cd cloned_hello
git log

Display Remote Repository Information
git remote -v
git remote show origin


List Local and Remote Branches;
All branches, both local and remote, are listed.
git branch
git branch -a

Modify original repo's README.md

Fetch Changes in the Cloned Repository;
cd ../cloned_hello
git fetch origin

Merge Remote Changes into Local Main Branch;
git merge origin/main

Create a Local Branch Tracking a Remote Branch;
git checkout -b greet

Add a New Remote and Push Branches

A new remote repository is added, and both the main and greet branches are pushed to it.
git remote add newremote <REMOTE_URL>
git push newremote main
git push newremote greet

What is the single Git command equivalent to fetching changes from a remote repository and merging them into the local main branch? git pull
**History**

Show logs:

git log
git log --oneline
git log -2, shows last two commits
git log --since="5 minutes ago" , shows commits from 5 minutes ago
git log --pretty=format:"* %h %ad | %s %d [%an]" --date=short

%h → short commit hash
%ad → commit date
%s → commit message
%d → decorations (branch, HEAD, tag)
%an → author name

Restore snapshots:

git checkout e6b9dd0 -- hello.sh   # first snapshot
git checkout HEAD~1 -- hello.sh   # second snapshot
git restore --source=master hello.sh  # latest version

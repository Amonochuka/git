**Moving File**s

Create lib directory and move file:

mkdir -p lib
git mv hello.sh lib/hello.sh
git commit -m "Move hello.sh into lib directory"


Create Makefile and commit:
git add Makefile
git commit -m "Add Makefile to run lib/hello.sh"
git/objects/ → stores actual snapshots of files and directories (blobs and trees). Evrey file in the
commit is stored here, compressed.

Usually referenced by SHA-1 hash. Used to reconstruct entire project history.

git/config → repo settings. e.g username, email- who adds the commits , where to push or pull
git/refs/ → pointers to branches and tags. e.g oops tag
git/HEAD → current branch or commit reference.--Makefile commit

**Branching**

git chekout -b <branch name>, create a local branch and switch to it
git checkout <branch name> access the branch name
Commit tree is ;

* 678ea8b (HEAD -> master) Add README.md
| * 1ace3f9 (greet) Updated Makefile
| * 20ce966 Modified hello under lib directory
| * 94d2c79 Adding greeter.sh
|/  
* 9767e7 Adding Makefile
* a02d413 Moving hello.sh to lib directory
* 0dda869 Adding author
| * 961b10f (tag: oops) Revert "Commiting and reverting"
| * 60ad918 Commiting and reverting
|/  
* 1c6f24f (tag: v1) Adding lines 4 and 5
* edc116f (tag: v1-beta) Adding comment on line 3
* e280c06 Adding hello.sh

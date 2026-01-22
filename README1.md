**Setting Up Git**

Install Git on your local machine from Git official website

Configure Git with your username and email:

git config --global user.name "Your Name"
git config --global user.email "you@example.com"

Create a work directory and initialize a repository:

mkdir -p ~/git/work/hello
cd ~/git/work/hello
git init

Check the repository status:
git status

** Git Commits**

Create initial file:

echo "Hello, World" > hello.sh
git add hello.sh
git commit -m "Initial commit: Add hello.sh with Hello World"

Modify hello.sh to accept an argument:

#!/bin/bash
echo "Hello, $1"

Commit the changes:

git add hello.sh
git commit -m "Update hello.sh to accept argument"

Add comments and default value:

#!/bin/bash
# Default is "World"
name=${1:-"World"}
echo "Hello, $name"

Make two separate commits:

Commit comment:
git add hello.sh
git commit -m "Add comment for default variable"

Commit value changes:

git add hello.sh
git commit -m "Update hello.sh default value logic"

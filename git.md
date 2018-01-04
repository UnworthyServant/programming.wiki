* Tutorial: https://git-scm.com/docs/gittutorial

### The Git object database
* Every object in the Git history is stored under a 40-digit hex name, which is the SHA-1 hash of the object’s contents.

```
git cat-file -t 5419
git cat-file commit 5419

git ls-tree 92b8
git cat-file blob 3b18

cat .git/HEAD
```
### The index file
* Examine index file: git ls-files --stage
* by default _git commit_ uses the index to create the commit
* by default _git diff_ compares between working and the index file; _git diff_ can also show us the difference between the working directory and the last commit `git diff HEAD`, or between the index and the last commit `git diff --cached`.
* A file is listed as "Changes to be committed", when is cached in the index file (_git add_). A file is marked "changed but not updated", if it isn’t reflected in the index.

### Other core concepts
* the HEAD link is supposed to always point to the branch you are working on right now.
* Objects are immutable.
* .git/index file is the index that describes your current working tree.
* keep in mind the difference between "working tree contents", "index file" and "committed tree"


### Commands
```
git config -l
git config --get remote.origin.url

git log --since="2 weeks ago"
git log -2 -p
git show HEAD
git show HEAD~2

git grep "test"

git update-index --add hello example
git diff-files -p
git write-tree
git diff-index --cached -p HEAD # compares a tree
git tag
# Copy repo
git read-tree --reset HEAD
git update-index --refresh
# Copy repo from remote
rsync -rL ../tuto/.git/ .git
git checkout-index -u -a
# Clone repo
git clone ./tuto/.git/ tuto4
git checkout
# Branch
git checkout -b mybranch
```


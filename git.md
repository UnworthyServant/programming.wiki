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

### Commands
```
git config -l
git config --get remote.origin.url

git log --since="2 weeks ago"
git show HEAD
git show HEAD~2

git grep "test"
```

 # Fixes

Undo last commit, keep changes:
```
git reset --soft HEAD~1
```

Find which commit deleted a file:
```
git log --diff-filter=D --name-only -- path
```

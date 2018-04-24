Delete last (unpushed) commit:
```git reset --hard HEAD~1```

Rebasing:
```
git checkout feature
git rebase master
```

Merge squash (merge as 1 commit):
git merge --squash -n feature/<name>
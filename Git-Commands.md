### Creating a repository
```bash
git init
git add .
git commit -m "first commit"
git remote add origin <url>
git push -u origin master
```
### Rebase
```bash
git rebase -i master
```
### Stash
```bash
git stash
git stash list
git stash pop
```
### Staging and resetting
```bash
git add *
git reset --soft HEAD~1
git reset --hard HEAD~1
git restore --staged *
```
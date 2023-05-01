## GitHub site
* [github.com/chrtHub](https://github.com/chrtHub)

## Git branch strategy (DRAFT)
* prod branch - `main` 
* dev temporary branches - `USER-dev-TOPIC` (e.g. `aaron-dev-ChartUI`)
  * USER to match the email of the branch owner (e.g. `aaron` for `aaron@chrt.com`)
  * TOPIC describes the main topic of the branch

## Git Workflow - Contributing & Maintaining (DRAFT)
0. Clone repo locally
1. Create and checkout a temporary branch (e.g. `aaron-dev-ChartUI`) - `git checkout -b aaron-dev-ChartUI`
2. Edit code and create a commit
3. Create new upstream branch (linked to local) and push first commit to it - `git push -u origin aaron-dev-ChartUI`
4. Push subsequent commits to existing upstream branch - `git push`
5. Open pull request, review pull request, merge branch into main, delete temporary branch (all on GitHub)
6. Checkout main branch, pull updates, and delete the temporary branch - `git checkout main && git pull && git branch -d aaron-dev-chartUI`

### Rebasing (DRAFT) [Modern Coder video](https://www.youtube.com/watch?v=f1wnYdLEpgI)
1. `git branch checkout main`
2. `git pull`
3. `git checkout aaron-dev-chartui`
4. `git rebase master`
5. `git checkout main`
6. `git rebase aaron-dev-chartui`
7. `git push`

## Git Commands
### Branches
`git checkout -b BRANCHNAME` - create and checkout branch<br>
`git branch BRANCHNAME`- create branch<br>
`git checkout BRANCHNAME` - checkout branch <br>

### Commits
`git add FILENAME` - add FILENAME file to staging area<br>
`git add .` - add all working directory files to staging area<br>
`git commit -m "MESSAGE"` - create new commit with message "MESSAGE"<br>
`git checkout COMMIT_ID` - checkout commit with id of COMMIT_ID, detached head mode

### Merges / rebase (DRAFT)
`git merge OTHERBRANCH` - merge to current branch<br>

### GitHub - Using Git with Remote Repositories<br>
`git remote` - show remote repository branches<br>
`git clone REPO_NAME` - clone a repository named REPO_NAME<br>
`git pull` = `git fetch` + `git merge`<br>
`git branch --set-upstream-to origin/BRANCHNAME BRANCHNAME` = set upstream repository for BRANCHNAME, commonly used when not on `main` branch
`git push origin main` - push code to main branch of origin repository (origin is a named alias for repo URL)<br>

## Git Reference
### Basic commands
`git --version` - check installed Git version<br>
`git init` - create empty Git repository<br>
`git status` - check working directory & staging area status<br>
`git log` - display all commits of current branch<br>
`git log --oneline --decorate` - show log with one line per commit<br>
`git ls-files` - list data in staging area<br>

### Deleting Data
`git rm FILENAME` - untrack (unstage) a file that was already deleted from the working directory<br>
`git restore FILENAME` OR `git restore .` - revert changes in untracked files (unstaged files)<br>
`git restore --staged FILENAME` OR `git restore --staged .` - untrack (unstage) file from staging area<br>
`git clean -df` - delete untracked files (unstaged files) from working directory, `d` for delete, `f` for force<br>
`git reset --soft HEAD~1` - revert branch head back 1 commit "softly" (without changing files in working directory and staging area)<br>
`git reset --hard HEAD~2` - revert branch head back 2 commits "hard" (do undo edits to files in the working directory)<br>
`git branch -D BRANCHNAME` - delete branch named BRANCHNAME<br>

## Resources
* [Commands Reference](https://git-scm.com/docs)
* [Git Cheat Sheet](https://training.github.com/downloads/github-git-cheat-sheet/) + [PDF](https://training.github.com/downloads/github-git-cheat-sheet.pdf)
* [Git Pro Book](https://git-scm.com/book/en/v2)
* [Git & GitHub - The Practical Guide (Udemy)](https://www.udemy.com/course/git-github-practical-guide/)
* [Patterns for Managing Source Code Branches](https://martinfowler.com/articles/branching-patterns.html)

# Git Commands
* See git history / log
`git log`

* Go back to previous commit (and play in this area)
`git checkout {commit id}`

* Go back to previous commit and commit code from here yb making a new branch
`git commit -b old-state {commit id}`

* Discarding unsaved changes, first stash then drop.
  * Stash : `git stash save --keep-index` 
  * Drop: `git stash drop` 

## Heroku

* Build non master branch on heroku (where 'test' is the branch and 'heroku' is the git remote) `git push heroku test:master`

# Links
* [How to revert Git](http://stackoverflow.com/questions/4114095/revert-git-repo-to-a-previous-commit)
* [How to discard unstaged changes](http://stackoverflow.com/questions/52704/how-do-you-discard-unstaged-changes-in-git#12184274)

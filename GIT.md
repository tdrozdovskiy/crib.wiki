## Creating the new branch from base commit and switch to it  

```sh
$ git checkout -b <name new branch> <base sha1-commit>  
```
## Cancelling the last commit

The `--amend` allows you to add new changes to the last commit.
```sh
$ git commit --amend
```

This command will cancel the last commit (but not the changes you made, they will be retained).
```sh
$ git reset --soft HEAD^
```

This command will remove the last commit
```sh
$ git reset --hard HEAD^
```

In case you published them, there is nothing else left but to make a commit that cancels a commit:
```sh
$ git revert commit-sha1
```
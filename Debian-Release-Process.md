# Debian Release Process
## Install git-buildpackag

`sudo apt-get install git-buildpackage`

## Update change log

`git-dch --since=committish`

Note: Commit used the from the last tag. Also,clean up the change log after generation.

## Commit changes made to change log
```
git add -u
git commit -m "Update change log"
```

## Perform a build test

`git-buildpackage`

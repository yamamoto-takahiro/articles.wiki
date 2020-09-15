## Commit the change that you makes to master to feature branch instead
Scenario: You made some commits, then realized you were checked out on master. You wish you could make those commits on a feature branch instead.

```shell
$ git branch feature
$ git reset --hard origin/master
$ git checkout feature
```

What’s happening: 
You may be used to creating new branches with `git checkout -b <name>` 
—it’s a popular short-cut for creating a new branch and checking it out right away
—but you don’t want to switch branches just yet. 
Here, git branch feature creates a new branch called feature pointing at your most recent commit, 
but leaves you checked out to master.

Next, `git reset --hard` rewinds master back to origin/master, before any of your new commits. 
Don’t worry, though, they are still available on feature.

Finally, git checkout switches to the new feature branch, with all of your recent work intact.

## Undo `git push`

```shell
$ git push -f origin last_known_good_commit:branch_name
```

Note: You need to make sure that no other users of this repository are fetching the incorrect changes or trying to build on top of the commits that you want removed because you are about to *rewind history*.

Then you need to 'force' push the old reference.


See also: `How to undo (almost) anything with Git`
https://github.blog/2015-06-08-how-to-undo-almost-anything-with-git/

## Edit commit message `--amend`
```shell
$ git commit --amend
```

To escape the text editor window to save the commit message, 
Press `esc` and `:wq` (`w` for write and `q` for quit)

Useful `vim` commands:
* Press `i` for insert mode
* `:q!` - to trash all changes
* `u` - to undo the last the command and U to undo the whole line

https://coderwall.com/p/adv71w/basic-vim-commands-for-getting-started

## Branch

```shell
git branch --set-upstream-to <origin/remote-branch>
```
sets the default remote branch for the current local branch.


I would advise you to make really small changes on branches and always delete your branch both locally and on GitHub (or whatever you’re using) to avoid polluting your repo.

If you want to automate that process;
```shell
# run inside your repo, should delete all the branches that have already been merged into master
git branch --merged master | grep -v "\* master" | xargs -n 1 git branch -d
```
Ref:
Should we remove a remote Git branch after merging to master?
https://www.quora.com/Should-we-remove-a-remote-Git-branch-after-merging-to-master

In Git, branches are just pointers (references) to commits in a directed acyclic graph (DAG) of commits. 
This means that deleting a branch removes only references to commits, which might make some commits in the DAG unreachable, thus invisible. 
But all commits that were on a deleted branch would still be in the repository, at least until unreachable commits get pruned (e.g. using git gc).

If the branch was merged into another branch before it was deleted then all of the commits will still be reachable from the other branch when the first branch is deleted. They remain exactly as they were.

If the branch is deleted without being merged into another branch then the commits in that branch (up until the point where the forked from a commit that is still reachable) will cease to be visible.

The commits will still be retained in the repository and it is possible to recover them immediately after the delete, but eventually they will be garbage collected.


Note that `git branch -d` would refuse to delete a branch if it cannot be sure that deleting it wouldn't leave unreachable commits. You need to use the stronger `git branch -D` to force deletion of a branch if it might leave unreachable commits.

Note also that unreachable commits, if they are present, are only those commits between the last tip of a deleted branch and either a commit that got merged to another existing branch, any tagged commit, or the branching point; whichever is later. For example in the following situation:

Ref
https://stackoverflow.com/questions/2613903/does-deleting-a-branch-in-git-remove-it-from-the-history

## Cloning repo via `https` instead of `ssh`
```shell
# npm using https for git
git config --global url."https://github.com/".insteadOf git@github.com:
git config --global url."https://".insteadOf git://

# npm using git for https
git config --global url."git@github.com:".insteadOf https://github.com/
git config --global url."git://".insteadOf https://
```

## GitHub Actions
https://github.com/features/actions

## Travis-CI
Setup automated testing on a Github repository with Travis-ci <br>
https://zonca.github.io/2017/09/automated-testing-travis-ci-github.html

Continuous Integration <br>
https://docs.python-guide.org/scenarios/ci/
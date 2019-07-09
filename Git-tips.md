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
## Undo `git push`

```shell
$ git push -f origin last_known_good_commit:branch_name
```

Note: You need to make sure that no other users of this repository are fetching the incorrect changes or trying to build on top of the commits that you want removed because you are about to *rewind history*.

Then you need to 'force' push the old reference.


See also: `How to undo (almost) anything with Git`
https://github.blog/2015-06-08-how-to-undo-almost-anything-with-git/


# git

## Stash cheatsheet

    $ git stash # Stash unstaged changes
    $ git stash apply # Unstash stashed unstages changes
    $ git stash branch my-new-branch # Unstash into particular branch

## List all remote branches

    $ git ls-remote --heads origin

## Archive repo to zip

    $ git archive --format=zip HEAD -o source.zip
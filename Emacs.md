# Emacs tips

## Hide/unhide extra details in dired

`(` key does it.

I also prefer having details hidden by default, hence [this line](/tail-call/.emacs.d/blob/daf4958c4ac1544f0fc6098e2991c1a3354fea78/init.el#L135) in my `init.el`:

```elisp
(add-hook 'dired-mode-hook 'dired-hide-details-mode)
```

## Edit file names in dired
`C-x C-q`. Handy for renaming a bunch of files.
# *sh and Unix

## Terminal signals
`^\` sends _SIGQUIT_.

## Firejail filesystem overlay
There's a [Firejail](https://firejail.wordpress.com/) utility for Linux that allows you to run programs in an overlay filesystem in which programs may change any files, but any changes are only saved within that overlay. It's also very easy to use:

    $ firejail --overlay ./very-suspicious-program.sh

## CheckInstall
There's a tool called [CheckInstall](https://wiki.debian.org/CheckInstall) that automagically creates `.deb`/`.rpm`/`.tgz` packages from your install scripts. I never used it personally, so I don't know how well does it work.

## sed in-place
`sed(1)` may edit a file in-place with `-i` flag. The `-i` flag accepts a parameter that is a backup suffix so you don't lose old file's content.

## macOS secure delete
`rm -P` overwrites file 3 times before deleting: with 0x00s, 0xFFs, and 0x00s again

    $ sed -i bak 's/foo/bar/g' *
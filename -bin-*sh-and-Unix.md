# /bin/*sh and Unix

## Firejail filesystem overlay
There's a [Firejail](https://firejail.wordpress.com/) utility for Linux that allows you to run programs in an overlay filesystem in which programs may change any files, but any changes are only saved within that overlay. It's also very easy to use:

    $ firejail --overlay ./very-suspicious-program.sh
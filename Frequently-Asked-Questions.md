# Frequently Asked Questions

## Git cannot create a file/directory with a long path

For technical reasons, Git for Windows cannot create files or directories when the absolute path is longer than 260 characters.

See e.g. [this thread](http://thread.gmane.org/gmane.comp.version-control.msysgit/14572)

## Git shows my non-ASCII filenames as untracked

See [Karsten Blees' excellent Unicode documentation](https://github.com/kblees/git/wiki)
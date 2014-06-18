True. Just like the Perl version, this needs a little effort to make a newer version easy to apply, by a willing volunteer.

In the msysGit repository (i.e. the development environment for Git for Windows), we upgraded packages only when we compiled them ourselves. (This is not the same policy as in the development environment slated to be used with Git for Windows >= 2.0.0: https://github.com/sschuberth/mingwGitDevEnv is fully based on MinGW's `mingw-get` system.)

For details please see:
https://github.com/msysgit/msysgit/issues/31 (currently closed) and then
https://github.com/msysgit/msysgit/wiki/InstallMSysGit#how-to-install-it,
along with a search of the msysGit Mail Archives e.g. https://groups.google.com/forum/?hl=en_US?hl%3Den#!searchin/msysgit/OpenSSH, to get the relevant background, 
as this is just waiting for someone to get in among this task, draft a solution and issue a pull request.

Remember that we need an MSys openssh, so you have to checkout the [msys branch](https://github.com/msysgit/msysgit/commits/msys) in [the msysgit](https://github.com/msysgit/msysgit) project.

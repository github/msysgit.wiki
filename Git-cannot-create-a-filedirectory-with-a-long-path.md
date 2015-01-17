Windows does not properly support files and directories longer than 260 characters. This applies to Windows Explorer, cmd.exe and many other applications (including many IDEs as well as bash, perl and tcl that come with Git for Windows).

For this reason, long paths support in Git for Windows is disabled by default.

That being said, long paths support for C-based git commands can be enabled by setting the **core.longpaths** option to true. Scripted git commands may still fail with this option, so use at your own risk.
Example: ````git config core.longpaths true````

See [this issue](https://github.com/msysgit/git/pull/110) and the current fix implemented [here](https://github.com/msysgit/git/commit/8439375065bebbc6ba6850cf164c9b206efe4676).


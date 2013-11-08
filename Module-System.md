# Module System

Prime's module system is purposefully very simple. There are no special package conventions, no module declarations and no need for a specialized package system installs. For Prime, the module and the file path have a one to one correspondence.

An immediate directive is used to import external Prime programs for a given a URI. The URI can be either a local path or a fully qualified URL

Local imports are used to load files internal to the current project and relative to importing file. This is the means by which Prime programs are built out of multiple files.

    import helper!

Global imports load files from remote resources given a URL and optional information describing the source control system and tag/branch to use.

    import git://github.com/openbohemians/prime lib/math 1.1!

Prime supports all major source control systems, such as git, hg, darcs and svn, as well more direct download mechanisms like http and ftp. In actuality, global files are cached to the local file system and are only download upon request by using the `prime` tool.

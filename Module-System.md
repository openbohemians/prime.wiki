# Module System

Prime's module system is purposefully very simple. There are no complex package conventions, no module declarations and no need for specialized package managers. For Prime, the module and the file have a one-to-one correspondence.

The `import` directive is used to load external Prime modules from a given URI. The URI can be either a local path or a fully qualified URL. Local imports are used to load files internal to the current project and relative to importing file. This is the means by which Prime programs are built out of multiple files.

    import test/helpers!

Global imports load files from remote resources given a fully qualified URL and optional information describing the source control system and tag/branch to use.

    import git://github.com/openbohemians/prime lib/math 1.1!

Prime supports all major source control systems, such as git, hg, darcs and svn, as well more direct download mechanisms like http and ftp. In actuality, global resources are cached to the local file system and are only downloaded upon request by using the `prime` tool.

Because standard libraries will be so commonly used, the fully qualified URL can be substituted for the basename of the library. So long as there are no local paths of the same name, Prime will assume that
the name represents a shortcut for a standard library. For instance, the previous example refers to Prime's standard Math module. To simplify we can instead write:

    import math 1.1!

Note, if we were to omit the version tag, Prime would assume the most recent tag available.

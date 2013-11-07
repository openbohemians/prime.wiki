Prime's module system is very simple. A special directive is used to import a given URI. This URI can be either the name of a standard library or a third party library in Prime's library lookup path or a full qualified URL.

A local import loads a file within the same project, i.e. relative to the current file.

    @import math.

A global import loads a file from a remote resource.

    @import git "git://github.com/openbohemians/prime" lib/math 1.1.

Prime supports all major source control systems, such as git, hg, darcs and svn, as well more direct download mechanisms like html and ftp.

In actuality global files are cached to the local file system and are only download upon request
by using the prime build tool.

Prime's module system is very simple. A special directive is used to import a given URI. This URI can be either the name of a standard library or a third party library in Prime's library lookup path or a full qualified URL.

    @import math 1.1.

    @import "http://github.com/fooman/prime-math/1.1/math".

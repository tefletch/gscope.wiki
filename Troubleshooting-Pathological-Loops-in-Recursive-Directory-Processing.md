Any source tree being recursively processed can encounter symbolic links that create infinite path loops.  Such pathological loops are rarely intentional (or needed) for any project.  They are usually created by accident.  When gscope encounters such a loop it will display the following error:

> G-Scope Error: Recursive File Tree Walk Error:  Too many levels of symbolic links

To "fix" this error, one must find the offending symbolic link(s) and remove or adjust them appropriately.

To locate the troublesome links, use the 'find' command.  In the example below, the root of your source tree is myproj/src:

> find -L myproj/src > dev/null

While trying to follow symbolic links, ‘find’ will print messages similar to gscope to stderr when it encounters pathological ones.
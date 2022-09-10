Any source tree being recursivley processed can encounter symbolic links that create infinite path loops.  Such pathological loops are rarely intentional (or needed) for any project.  They are usually created by accident.  When Gscope encounters such a loop it will display the following error:

> G-Scope Error: Recursive File Tree Walk Error:  Too many levels of symbolic links


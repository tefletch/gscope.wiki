### Version 2.2 AND Version 3.3  (04/25/2017)
* {gscope, gscope3} Modified tooltip and default values for text editor preferences.
* {gscope, gscope3} Moderate Refactoring: Reduce reliance on global variables.
* {gscope, gscope3} De-clutter/simplify "gscope_main" (Main Window) widget tree
* {gscope3} Fix broken gscope3 build
* {gscope, gscope3} Remove unnecessary hard-coded font override in fileview window.
* Treat UTF-8 encoded unicode BOM marked file as an ASCII file (not a binary file).  In the interest of maximum compatability, treat BOM marked files as ASCII. There is some inherent danger in this because 8-bit extended-
ASCII characters (if present) can play havoc with the Gscope compression/search system.  For now we're going to err on the side of being "more open".
* {gscope3} Fix a missing null-termination bug.
* {gscope, gscope3} New Feature: Optional site-specific default configuration. Gscope comes with a pre-configured user configuration for first time users.  If those settings are not satisfactory, an optional 'site specific' defaults override can be created.  This is most useful in a multi-user installation.

Create a new 'default' settings file using Gscope [Options-->Startup Preferences] and then copy that modified file to the same directory where the Gscope binary is installed.  The default location for saving user preferences is ~/.gscope/gscoperc

* {gscope3} Finalized the glade configuration for gscope3.  The gscope UI functionality under gtk3 is now almost fully implemented.



### Version 2.1 (12/15/2016)
* Initial open source release of gscope
### Version 2.18 and Version 3.18 (12-Apr-2018)
* Eliminate Gscope start-up noise on the shell command line when automatic source file generation is enabled.  This issue surfaced on Ubuntu systems that link the System Shell (/bins/sh) to /bin/dash.  Issue resolved by utilizing Posix compliant redirection.
* Added improved auto-generated source file statistics to session info (i) tool-tip.
* Reconciled Gscope/Gscope3 user interface differences [Gscope UI layout --> Gscope3 UI layout].  Both versions present a similar experience.  Reminder: Both versions implement full functionality [they always have].
* The most visible UI difference is the addition of the [View] top level menu item to Gscope [it now mirrors Gscope3].
* Added new Main Menu item [View-->AutoGen Errors]

### Version 2.16 and Version 3.16 (23-Mar-2018)
* Upgraded Static Function Call analysis.
  * New/improved Browser window layout and functionality.
  * Added column width adjusters and removed column-width sliders
  * New default custom-style properties for Browser-related widgets.
    * New header style
    * All expanded nodes are rendered in a colored box.
  * Significant browser code refactoring and readability improvements.
  * Browser support data simplification/reduction.
  * Add Location info [file and line #] to each node of the call tree (just hover over the node of interest)
* Eliminated stray leading character in "Find all functions" operation displayed results.

### Version 2.14 and Version 3.14 (28-Feb-2018) (Beta Release Only)
* Add Static Function Call analysis.  To access, right-click on any search result record and select the "Static Call Analysis" context menu option.

### Version 2.12 and Version 3.12 (05-Oct-2017)
* Added built-in support for several popular text editors that don't utilize the quasi-standard unix-style command line arguments [for offset editing in a file]:
  * Microsoft VS-Code editor (code)
  * Atom editor (atom)
  * Sublime editor (subl | sublime_text)


### Version 2.10 and Version 3.10 (18-Aug-2017)
* For the first time in more than a decade, updated the (cscope-originated) scanner for gscope.  The change handles some valid C source scenarios that were confusing the old scanner.  On a large source file repository, with millions of symbols, this fix causes the cross reference information for thousands of mis-characterized symbols to be catalogued correctly [or at least "better"].  The largest improvement is the detection of C function "Definitions" [the target of the fix] that were previously missing, but there were plenty of other incidental improvements.  Most folks never saw the old problem so don't expect massively different results.
* Fixed a corner-case file descriptor leak.
* Fixed a corner-case buffer-overflow vulnerability.
* Introduced a performance enhancement for the recursive source search logic.  Tree walking is appreciably faster.
* Fixed a fread() function call corner case [ignored short-read return value].


### Version 2.8 and Version 3.8 (02-Jun-2017)
* Fixed a bug where gscope would occasionally [and incorrectly] add a _DIRECTORY_ [whose name happened to match a source base filename] to its source _FILE_ list.
* More autotool [config.h] cleanup
* Fixed a bug where results and status info were corrupted because the search term happened to contain pango markup characters [that weren't properly escaped].
* Add asprintf() check to autotools configuration, substitute local implementation if GNU functionality is not available on the build platform.
* Change fileview back to monospaced font.  Fixed bugs in gscope3 [GTK3] implementation of fileview.
* Gscope3: Fix up GTK3 default style modifications for treeview.  Recent GTK3 versions seem to have broken the gscope customized treeview rules highlighting style (again).  Give up on rules-hint (simulation) for now.
* Modified the gscope recursive source file search function to always ignore CM-tool meta-data directories [.svn & .git].
* Fixed a buffer overflow bug.  Faulty buffer overflow logic was allowing large symbols to overrun the internal search pattern buffer [di-code expansion was not being properly tracked].  The bug only showed up when ridiculously large [>500 byte, 8-bit, UTF8-Encoded symbols were encountered].  Fixed the overflow logic and expanded the max allowed symbol size to 1024 bytes.  Any [expanded] symbol larger than 1024 will cause gscope to complain, and it will truncate the symbol.


### Version 2.6 AND Version 3.6 (12-May-2017)
* Lots of code cleanup
    * Elimination of virtually all application global variables
    * Incorporation of fixes suggested by various static analysis tools
    * Consolidation all all pre-callback initialization tasks into one location
    * Replaced many [carefully crafted, but vulnerable] static working buffers for sprintf() with asprintf().  Since asprintf() is a "non-standard" C library GNU extension some concern has been expressed about gscope portability.  The decision to migrate is based on the belief that currently [lack of support] is limited to a small and diminishing collection of targeted distros/platforms [Used for software development].
* Replaced instances of the "weak symbol" hack [for dealing with very old GTK 2.x libraries] with explicit version checking.
* Lots of autotool cleanup [thanks to HBBroeker]
* Fix Gscope3 "make install" to copy the UI xml data file to the proper installation location.


### Version 2.2 AND Version 3.3  (25-Apr-2017)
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



### Version 2.1 (15-Dec-2016)
* Initial open source release of gscope
<font color="green">'''Version 1.48'''  9/22/2016 (General Release)</font>
* Improved messaging for auto-source generation errors (protobuf source generation).
* Re-sync with open-source Cscope lexical scanner [it's been 10 years]
* Fixed an actual bug in the upstream scanner code related to parsing of the #endif directive.   An overly greedy {comment} regular expression was swallowing actual code that existed between two sets of /* */ [multiline] comments.  When first comment had the form of /*<anything>**/  <font color="blue">(note the two *'s) like: /******/</font>, in the special case of #if immediately following a #endif.   For example:
<pre>#endif <comment 1 with **/>
<actual code>
<comment2>
#if 
</pre>
was erroneously matched as a single comment and swallowing the <actual code> in the process.  The practical effect of this bug was to corrupt the curly-bracket depth count for a file causing all subsequent function definition to be missed by the cross-reference builder.  Only the "function definitions" were missed, the function name was captured as an identifier.
* The lexical analysis statistics on the Session Statistics dialog were a little cryptic and misleading.  Cleaned up the definitions and formats. 


<font color="green">'''Version 1.46'''  5/12/2016 (General Release)</font>
* Fix bugs and small memory leaks in new context pop-up menu functionality
* (Context pop-up enhancement) Replaced system() calls with non-blocking fork/exec - improved portability and more consistent behaviour across different Linux distributions. 
* (Context pop-up enhancement) Added support for "containing directory" path names that have ' ' (space characters) in their path


<font color="green">'''Version 1.45'''  4/27/2016 (General Release)</font>
* Add context pop-up menu to Gscope results treeview (right button click or shift-F10).  User can now open a terminal or file browser in the containing folder of the selected result.  The user can also "Quickview" the selected item using the built-in Gscope file viewer.


<font color="green">'''Version 1.44'''  3/21/2016 (General Release)</font>
* Moderate source code updates to allow (mostly) common source support of GTK2 and GTK3.  Core application functionality should not be impacted.
*Fix obscure buffer overflow [stack corruption/crash] in "find C identifier" search.  Performing a C-identifier search with ignoreCase enabled, and a source file with a C-token larger than 250 characters would crash Gscope.  Gscope now supports ridiculously large 500 byte (MAX_SYMBOL_SIZE) C-symbols/tokens (and truncates the search term if a "longer" symbol is encountered in the source).  It also complains, about "too long" symbols without causing a segfault.



<font color="green">'''Version 1.43'''  10/27/2015 (General Release)</font>
* Verify (and fix if needed) the 'pixmap path' in $HOME/.gscope/gtkrc (GTK config/customization file)


<font color="green">'''Version 1.40'''  10/27/2015 (General Release)</font>
* Bug Fix: Enable "Directory Ignore" functionality to deal with a user-supplied "null" (empty) ignoreDir string.  
* Automatically append universal ignore directory-list (:cscope_bld:) to user-supplied ignored-list for all source search operations.  The autogen "build" directory should never be included in the Gscope cross reference.
* Bug Fix: Disable autogen source file creation if the Gscope "nobuild" option is selected.  (Fixes: "-d option causes segfault" defect).


'''Version 1.42 (limited test release)'''  10/23/2015
* Change default configuration for the autogen "Source Cache Location" from "/work" to "/sirius/work".
* Remove the deprecated '-u' command line option.
* Bug Fix: AUTOGEN_addproto() was not handling absolute path names properly.  It was assuming that it was always passed a relative path name.  It has now been modified to handle either type of input.


<font color="red">'''Version 1.40'''  10/16/2015 (Recalled 10/15)</font>
* General Release of all Version 1.39 (beta) functionality.
* Fix a sscanf() buffer-read overrun found by valgrind.  The overrun has existed for a long time and has been harmless.  This change prevents the overrun and should not have any visible impact on gscope functionality.
* Fix memory leak introduced by a recent change.
* Update Messaging to show the name of any file that causes a gscope "can't get source line" internal error.
* Add Autogen (file count) statistic to "info" tooltip.
* Absract the names for the Autogen Gen/Bld symlinks (to make it easier to change them later on).


'''Version 1.39 (beta1 thru beta 6)'''  9/08/2015
* Add protobuf derived object source files to Gscope cross reference.  Gscope now handles protobuf compiler output [auto-generated .c and .h files].  See <b>Automatic Source Code Generation section</b> on <b>Cross Reference</b> tab of <b>Preferences</b> dialog. Autogen support is enabled by default and is shipped with default settings that will work for most Sirius developers.  The core functionality includes:
**Tracking .proto file additions and deletions.
**Only "compiling" .proto files that are new, or have changed.
**Resolution of all .proto file "includes" (when targeted files are within Gscope's search scope).
**Handling for duplicate .proto file names (using unique/conventional pathnames)
**Support Multiple simultaneous: single-user sessions and multiple-users.
**Support local storage while allowing access from multiple workstations.
**Handling of protobuf compiler errors (graceful ignore)

* Refactored "quick pick" temporary preferences override functionality (the "options" menu).  The original code was so confusing that it led to internally inconsistent management of several application settings.
* Fixed a very old memory leak that occurred when a cross-reference rebuild is executed.
* Fix an initialization bug in the preferences dialog that was improperly setting "source_entry" UI elements insensitive when Gscope was started in "non-recursive" source-search mode.
* (beta 2) Updated all Gscope URI links to point to the new HPI instance of HPEDIA (hpwiki.int.hp.com).
* (beta 3) Add string overflow protection for settings configured via GtkEntry widgets in the preferences dialog.
* (beta 4) Completed gtksourceview 2.0 migration (fixed remaining 1.0 legacy errors).
* (beta 4) Added syntax highlighting for Makefile and *.mf files in file viewer (no-editor option)
* (beta 5) Fix multiple (potential) static buffer overflows in auto_gen.c.  Improved buffer "right sizing" as well.
* (beta 6) Replace an ERROR pop-up window inadvertently created when gscope is in -b (batch: non-gui) mode with a message to STDERR.
* (beta 6) Remove an extra '/' character from the 'datadir' path specification when Gscope is creating a cross-reference to a non-CWD location  (-f <path> option).
* (beta 6) Fix a bug in autogen initialization where the autogen_bld symlink was being created in the wrong location when the -f <path> option was specified.  Also created the boilerplate/placeholder for autogen garbage-collection functionality.
* (beta 6) Add a pop-up notification for FTW (recursive source search) failures.  Previously, these failures (e.g. "Too many symlinks/loop" were just silently aborting the recursive source tree walk.
* (beta 6) Add autogen_cache garbage collection functionality along with relevant preference (autogen cache threshold)
* (beta 6) Add the capability to add a Version specific release message to the "Gscope Updated" pop-up window.



<font color="green">'''Version 1.38'''  6/12/2015 (General Release)</font>
* Report results-field overflow status to STDERR. Instead of just truncating excessive length strings for each field, quantify the overflow.   Also flag any file not using Linux 'newline' file format.  Note:  The Sirius code base has so many file exceeding the 512 character source line length limit, that only source lines greater than 15,000 characters are reported.  Smaller overflows are just quietly truncated.   Hopefully we can dial down MAX_CRAZY_BIG_SIZE over time.
* Change the version update notification dialog to a new style dialog that includes a hyper-link to the Gscope release notes.
* Replace all system() calls to FireFox with gtk_show_uri() -- (launch the default application to render the URI)
* Clean up and modernize the Gscope about dialog.
* Cref builder update:  Remove temparary gscope database name transition logic.  [cscope.out --> cscope_db.out].  This has been in place for months and everyone should be transitioned by now.


'''Version 1.37'''  5/15/2015  (Beta users only Release)
* Add "Transient parent window tracking" to keep pop-up message dialog windows co-located with the 'parent' top level window.  During startup, the top level parent is '''gscope_splash_window'''.  The rest of the time, the parent is '''gscope_main'''.
* Modified search results display to be tolerant of any "crazy-big" entries for any results field [source line text, line number, file name, function name].  Any entry that exceeds the threshold for that particular field is truncated and ellipsized.  In addition to providing more human readable results, this change will improve results rendering times when a large number of matches occur.
* Result-line counting optimization.  Again most beneficial when a large number of match results are displayed.


<font color="green">'''Version 1.36'''  3/24/2015 (General Release)</font>
* Enable up/down arrow-key scrolling in the Gscope search result list.
* Internal Clean-up and Re-factoring - stability and maintainability improvements.
* Increase maximum supported source line length to 500,000 characters.  Ridiculously high, but some machine generated source files create even larger lines.   If a line overflows 500,000 characters, the search results will get an error and provide an offset value.   You can find the offending file by editing the Gscope search results file (in /tmp) and going to the line in the results file that matches the offset value.   The offending source line is usually a few lines before the line at "offset value".   Make sure you use an editor that can handle millions of lines of results. 
*Performance note:  After Gscope records a multi-million line result, it can take a few minutes to render the results.  For example, a result of 6.7 million hits, takes approximately 2 minutes to render...Gscope is not hung.  It just takes a long time to load the list widget.


'''Version 1.35'''  1/7/2015  (Not-Released)
* Refactored callbacks.c.   Split into:  callbacks.c, view.c, time_shift.c and decode.c
* Replaced all depricated gdk_pixbuf_unref() calls with g_object_unref()
* [potential] Buffer overrun fixes [missing/incorrect printf formatting strings]
* Convert from gtksourceview-1.x to gtksourceview-2.x
* Fix info/error/warn pop-up dialogs [re-enabling pango markup within mesages].


<font color="green">'''Version 1.34'''  10/17/2014 (General Release)</font>
*Create a Gscope-specific "info" icon.  Various gtk styles use lame gtk-info (stock) icons.  This keep the Gscope status bar consistent across desktop themes.
*Fix a cross-reference rebuild re-entrancy (crash) corner case [user requesting a rebuild while a prior rebuild is still in progress].


<font color="green">'''Version 1.33'''  5/14/2014 (General Release)</font>
*Minor fixes to save-results dialog behavior.
*<font color="red">Version 1.33 is the final release for 32-bit systems.  All future releases will be for 64-bit systems only.</font>


<font color="green">'''Version 1.32'''  2/26/2014 (General Release)</font>
*Bug fix:  Perform a periodic cross-reference update check even if a search operation did not find a match. Previously, an update-check was only triggered when a search produced a match.  The original intent is to provide a periodic check triggered by any search request [not just successful searches].
*Eliminate redundant gtk_config_file parsing.
*Add the source directory path to the Gscope title bar.  This makes it easier to identify specific Gscope instances from the desktop window list.
*Move Cross-reference re-build progress bar from independent window to a temporary overlay of the gscope_main status frame.


<font color="green">'''Version 1.31'''  10/3/2013 (General Release)</font>
*Add a custom treeview "interactive search" function to support substring matching.  This function will be used for all query-results column searches.  The default GTK search function was too restrictive (matched from beginning of string only).
*Bug Fix:  Perform a periodic cross-reference update check even if a search operation did not find a match. Previously, an update-check was only triggered when a search produced a match.  The original intent is to provide a periodic check triggered by any search request [not just successful searches]. 


<font color="green">'''Version 1.30''' 9/26/2013 (General Release)</font>
*Bug Fix:  Initialize Cross-Reference periodic check timer at application start-up.   Previously it was not initialized until the user performed their first search operation.
*New Feature:  Add "Clear Query Field" button.


'''Version 1.29''' 9/18/2013  (Not-Released)
*Bug fix:  Prevent Nested/Re-entrant search function calls (which were causing segmentation faults).
*Feature Enhancement:  Add 'Cancel' button support to all search functions (not just Find-String and Find-Regex)


<font color="green">'''Version 1.28''' 9/9/2013 (General Release)</font>
*Update source file search mode [Recursive/Non-Recursive] status icons.
*Bug fix: Query Input whitespace cleanup logic:  Eliminated a strcpy() call with overlapping strings.  Bug was causing valid search patterns to fail.  Only occurred when query had leading white-space.
*Bug fix: Rebuid Cross Reference progress bar was appearing on all desktop workspaces.
*Add support for "local" configuraton override file (A file named 'gscoperc' in the CWD).
*Bug fix: "Find Symbol" search was not displaying the correct function context for symbol matches.  It was marking everything as <global>.
*Fix minor memory leaks.
*Bug fix:  Fix a cross reference build bug when -S command line option is used
*Add Cross Reference status icon/button.  Blue icon [[file:Refresh_blue.png|20px|link=]] indicates cross reference is up-to-date.  Red icon [[file:Refresh_red.png|20px|link=]] indicates cross reference is out-of-date.  Clicking on the blue icon will initiate an immediate cross reference status check [there is a periodic automatic check as well].  Clicking on the red icon will rebuild the cross-reference database.


'''Version 1.27'''  8/28/2013  (Not-Released)
*Internal cleanup:  Dead code removed.  No functional change.
*Internal fixup: Match all g_malloc() calls with g_free() calls.  Improve dynamic memory management consistency.


<font color="green">'''Version 1.26''' 8/14/2013 (General Release)</font> 
*Automatically remove leading whitespace from query input for the following searches: "Find C identifier", "Find definition of", "Find functions called by" and "Find functions calling".
*Add Gscope upgrade notification to start-up sequence (Dual purpose:  Inform the end user and provide a programatic "hook").
*Implement default Gscope database name migration from cscope.out to cscope_db.out.  The new Gscope database schema was causing a problem with Vim/Cscope integrated functionality.  Solved the problem by migrating all Gscope users to a new default database filename (no longer overloading the cscope.out filename).  Note:  The new default filename was chosen to match the pre-existing Git-ignore pattern "'''cscope*'''".
*Update "Usage" information to include previously missing info regarding source files as arguments.
*Add delimited-list entry validation for all delimited-list fields in the Preferences dialog.  Added error handling for badly formed lists (go back to prior setting/value).


'''Version 1.25''' 8/7/2013 (Not-Released)
*Add 7-digit source line number support (That's 1-10 million lines in a source file folks!).  Previously, Gscope maxed out at 999,999 lines per source file.
*Fixed a bug in refactored text/egrep search where we were running out of file handles (due to a missing fclose() call).
*Fixed another bug in refactored text/egrep search where source files that don't end with a newline character weren't being handled properly.


'''Version 1.24''' 8/5/2013 (Not-Released)
*Reset "Previous Query" value whenever the "IgnoreCase" setting is toggled.  This fixes a Smart Query bug.  Now, changing case sensitivity is equivalent to changing the search pattern.
*Refactor SEARCH component.  Replaced cscope private implementation of egrep library with the POSIX regex function library.  All searches that support regular expressions will produce consistent results for any specific expression.


'''Version 1.23''' 7/24/2013 (Not-Released)
*Add menu option to access Gscope Release Notes Wiki.


'''Version 1.22''' 7/23/2013 (Not-Released)
*Fix class-defect with application configuration "list" variables.  Most <b>list</b> variables [that don't have a NULL default value] were not properly handling a null-list value.
*Change search results treeview column width properties from GROW_ONLY to AUTO_SIZE.  This adjusts the column size after every search.  Search results treeview column widths will expand or contract based on the 'widest' results from the most recent search.
*Fix a UI bug where the Preferences dialog (retain input when seach fail checkbox) was not properly tracking the current state of the retainFail setting.
*Clean up find_symbol() search code.  Eliminated redundant code and some bad structure.  Should not change search functionality (other than making it slightly more efficient).
*Add help commands and buttons to Main Menu and Preferences Dialog.  [Links to Gscope Wiki pages]


'''Version 1.21''' 7/22/2013 (Limited Release)
*Add the -b (refOnly) command line option.  This option only (re)builds the cross-reference.  It does not start the GUI. Typically this option is used for offline (non-interactive) cross-reference updates.


<font color="green">'''Version 1.20''' 6/13/2013 (General Release)</font>
*Changed default value of "ignored subdir list" from :build:validation: to just :validation:.  '''Warning: existing Gscope users should carefully examine their own version of this configuration setting'''.  The new [tree-level independent] directory exclusion filter might produce some undesirable result.  In particular, most people will no longer want the :build: entry to remain in their exclusion list.
*Implement "Save Search Results as..." functionality.  Can now save .html, .txt or .csv copy of the "current" search results.
*Clean up issues found by GHS static analysis tool.


'''Version 1.19''' 5/1/2013 (Beta Release 5)
*Add "Retain input on search failure" to the preferences dialog.  When set to 'on', the input entry field is NOT cleared when the corresponding search operation fails.  When set to 'off' the classic behavior [clear input field on failed search] occurs.


'''Version 1.18''' 4/29/2013 (Beta Release 4)
*Add "Single Click Result View" configuration item.  When set, the appropriate file is opened with one mouse click on the "query results" pane.  *Updated the Source File Search directory exclusion filter to apply to the entire search tree hierarchy, not just the root level of the source tree.


'''Version 1.16''' 4/19/2013 (Beta Release 3)
*Add support for source lines up to 32700 characters long.  Sirius has some [auto-generated] source lines that are 13,000+ characters long.


'''Version 1.15''' 4/17/2013 (Beta Release 2)
*Clean up button theme and add highlight to "last query executed" button.


'''Version 1.14''' (Beta Release 1)
*Move important start-time warning/info messages from STDERR (console) to interactive/modal start-up message dialogs.
*General messaging cleanup.
*Implement "Clear Query History" function.
*Implement Save/Load/Delete Query-Snapshot function.


'''Version 1.13''' 4/1/2013
*Fix hang when database REBUILD is executed


'''Version 1.12''' 2/26/2013
*More refactoring of "Display" functions
*On program start-up, bring up splash screen immediately.  There may be a short pause before the progress bar starts to update.


'''Version 1.11''' 3/25/2013
*Fix application pixmap search settings.  Default pixmap search path is a function of two build variables PREFIX and PACKAGE (e.g. PREFIX=/sirius/tools/gscope/share, PACKAGE=gscope-1.0).
*Update the default gtkrc template to utilize the new Gscope textured button theme.  
*Add versioning and auto-upgrade of the ~/.gscope/gtkrc file.  Anyone using this version (or later) of Gscope will have the new button theme installed automatically.  This theme is backwards compatible with older versions of Gscope.


'''Version 1.10''' 3/18/2013
*Added "Session Status" icon (with informative tooltip) to the status bar on the main window.
*Updated the implementation of the -r <file> command line option.  This option allows the user to specify a non-default gscope-startup preferences file via the command line.  Users who have a need for more than a single Gscope preferences configuration can now have as many as needed.


'''Version 1.9'''  3/14/2012
*Clean up Gscope version handling/reporting
*Update Gscope "usage" messaging
*Turned on menu icons.  This original functionality was lost when the Gnome project changed the default style behavior to OFF.
*Added a configuration item to toggle menu icons off or on.


'''Version 1.8''' 3/12/2013
*Fix the broken -i <file list> command line option
*Eliminate the -C (ignoreCase) command line option. This function is still available through the preferences dialog.
*Fix segmentation violation when the "Rebuild Database" command is executed.


'''Version 1.7''' 3/8/2013
*Revert to old hash function.  New hash function lookup marginally improved, but hash table construction was significantly slower.  Made the hash function a build-time selectable option
*Implement Cross reference build performance statistics
*Add detection of non-ASCII TEXT files (and skip them).  Sometimes a binary file would match the source file search criteria and cause the parser to crash.  This issue dates back to the original Cscope.


'''Version 1.6''' 2/19/2013 (Baseline release for performance profiling)

*New cross-reference build algorithm (performance and bug fixes
*Updated Source File Search tab in Preferences Dialog
*Remove all (obsolete) vpath functionality
*Convert the source file hash table from a mod-prime-number hash to Bob Jenkins lookup3
*Refactored full/incremental cross-reference build manager.
*Fixed/Refactored source file list construction.
*Optimized cross-reference database format (10% size reduction)
*Refactored search module.
*Fixed incorrect session statistics.
*Free all unused hash tables once the cross-reference (re)build is complete.


'''Version 1.5''' 11/30/2012
*Fix a segmentation fault that occurred whenever the "sessions statistics" dialog was opened more than once.
*Added multi_linux project files for building and debugging using Green Hills Multi.

== Category ==
[[Category: HP Inc]]

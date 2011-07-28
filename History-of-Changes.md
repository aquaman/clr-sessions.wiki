This page lists the history of changes made to the CLR-SESSIONS framework.


# Version 2.1

### Changes:

SCAN.RB

* Added new #BUILD section to the session sheet template, by request (see Issue #6 in the GitHub Project Issues)

# Version 2.0

Major rewrite and restructuring of the framework. Most notable changes were:

1. folder structure
2. SBT_CONFIG.YML configuration file (NEW)
3. available in GitHub

### Changes:

SBT_CONFIG.YML (NEW)

* Customisable session sheet template. Some sections are required and many can be omitted (e.g. skip the TBS sections if you don’t care about the metrics)
* Customisable Time-box lengths. (one of my favourite features) Change the session time-box length values to match your team/project needs.
* Folder locations (note that “approved” and “submitted” are still hard-coded)
* Personal identification (for creating new session sheets)
* Logfile name; date and time formats used when creating new session sheets

CREATE_NEW_SESSION.RB (NEW)

* Does just that - located in the “submitted” folder, it creates a new blank session sheet based on the sections enabled in the SBT_CONFIG.YML file.
* Requires the “personal information” and date/time formats from the config file to work.
* It should automatically open the new session sheet in a text editor of your choice. (edit this script to customise the editor launch command as required)

REPORT.RB

* Reads new SBT_CONFIG.YML file
* HTML report content automatically adjust based on session sheets sections and data included in the metrics files
* Inserts actual time-box length in the HTML reports
* Updated to work with Ruby 1.9.2
* Source code - methods renamed and documented (visible with rdoc)

SCAN.RB

* Reads new SBT_CONFIG.YML file
* Complete handling of customisable session sheet sections. Certain metrics calculations and files are skipped if there is no data for them.
* Most of the source code was rewritten - including methods renamed and documented (visible with rdoc), new error checks and messages added, updated wording of existing error messages, and updated to work with Ruby 1.9.2
* Improved error handling - only shows you the error messages you need to see.
* #LTTD_AREA section now included as an available option if desired
* Date-Time Collision Validation (DTCV) - prototype feature. It checks that session sheets submitted by the same tester do not overlap by a certain amount of time (e.g. 10 minutes).
* Enhanced data sorting in the metrics reports generated.

SEARCH.RB

* Changed the output filenames from [SHEETS.BAT & SHEETS.TXT] to something more informative.
* OPEN_SEARCH_RESULTS_SHEETS.BAT contains the search criteria within it as a comment -- so that you can recall what you searched for to return the sheets listed.

TODOMAKER_WIN_XLS.RB

* File renamed to be clearer about which OS and input file type it works with.
* Reads new SBT_CONFIG.YML file
* Only creates the session sheet sections that the config file says you want

***

# Version 1.3

### Changes:

Private release to several clients.  Minor bug fixes to the tools.

Modified SCAN.RB so that it used command-line switches to enable/disable different parts of the session sheet template. While this worked okay, it was an incomplete implementation.

# Version 1.2

### Changes:

REPORT.RB

* Added colour to the HTML reports

SCAN.RB

* START section - Timestamp may now be in 24-hour format (i.e. HH:MM)
* Enhanced “Error” message output in the SCAN.LOG file
* Removed the TBS addition check that allowed a sum of 99 or 100


# Version 1.1

### Changes:

SCAN.RB

* Improved Date sort algorithm for creating 2 'breakdown' metrics files when the session sheets spanned different years
* TASK #DURATION multiplier now allows decimal values. (e.g. "short * 2.5")
* Added “Warning” checks - e.g. looking for [tab] characters and other minor things like missing values in the #AREAS section

TODOMAKER-ORIG.RB

* Port of the original Perl script that reads the `todos.txt` file as input.

Feature not publicly released at this time was the addition of an “LTTD_AREAS.INI” file to the framework. This INI file listed the areas from the Low-Tech Testing Dashboard that we maintained on a whiteboard.  I added a new #LTTD_AREA subsection to the session sheet template and the SCAN tool checked that the values entered here matched those listed in the corresponding INI file. I created several other Ruby programs to generate reports based on these values. These scripts were not released either.

# Version 1.0

This was the initial port from Perl to Ruby. The file/directory structure and functionality mirrored the original tool format closely. One important change is that the COVERAGE.INI file only needs to be in one place instead of multiple locations.

### Changes:

SCAN.RB

* ET Session sheet filename check now allows either 2 *or* 3 Tester initials as valid.  (Used to *require* 3 initials)
* Script no longer stops when the first parsing error is encountered. (It still stops if a required INPUT file is missing, but not for parsing errors)
* Session sheet Text blocks now automatically strip out the trailing blank lines
* START section - Date and Time values are now more flexible (e.g. year formats, AM/PM case, embedded spaces)
* `breakdowns.txt` metrics file is now sorted in reverse (Date+Time) order rather than just reverse Date order

SEARCH.RB

* The Session sheet sorting is now: Ascending by (filedate)+(tester initials)  (Before, it used to just be by (filedate) and *randomly* by (tester initials) which bugged me.)
* Script now exits if *no* search criteria is specified, rather than matching *all* the sheets
* Changes to the output file `sheets.bat`

TODOMAKER.RB

* Now directly reads from `C:\Sessions\todo.xls` via the Ruby 'win32ole' library rather than having the user convert the spreadsheet contents to `todos.txt` first. (As a result, this particular script is now tied to the Windows environment.)

### Fixed Bugs:

REPORT.RB

* Corrected spelling errors in the original HTML template files
* The Time field sorting is now correct in the reports - incorrect in original Perl reports
* Ruby date and time formats are now padded with leading 0’s (i.e., default Ruby format is different from original Perl report output)

SCAN.RB

* BUGS and ISSUES item labels are now case independent
* Ruby calculations are more accurate than the Perl output (bonus)
* Error message typos corrected
* Removed redundant error-checking and added missing error checks in a few subroutines/methods
* CHARTER VS. OPPORTUNITY section - values now ignore spaces


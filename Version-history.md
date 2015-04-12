# Version history
## 3.2.12 (2015-03-12)
Bugfixes:
* Fixed bug that broke the extension on Firefox 36+

## 3.2.11 (2011-01-08)
New Features:
* Added to Web Developer menu of Firefox 4.0

Bugfixes:
* Fixed issue with saved regular expressions and highlighting colors not being readable from XPI caused by changes in the addon manager of Firefox 4.0 (affected new installations only)

## 3.1.10 (2010-07-20)
New Features:
* New translations: Bulgarian, Turkish

Changes:
* Special characters helper doesn't take focus anymore
* About dialog reworked to show contributors
* Firefox 4.0b8pre compatibility
* Raised minimum Firefox compatibility to 3.0

Bugfixes:
* Temporarily disabled Java interpretation for Mac OS because of problems with Java Embedding Plugin
* Fixed interpretation of search strings, that contain HTML markup characters (thanks to Zsolt)
* Results field doesn't scroll to top on changes anymore (thanks to Sebastian)
* Fix line break behaviour in the case "Display spaces" is enabled
* Fix display of spaces at the beginning of a line in the case "Display spaces" is disabled
* In case highlight levels or saved expressions are just readable buttons for changing or deleting them are now disabled 

## 3.0 (2010-02-13)
New Features:
* Interpretation of expressions now (optionally) done by Java instead of JavaScript (therefore added new "Advanced" tab in options dialog)
* Submatch highlighting (requires Java)
* Font preferences for standard and highlighted text in result pane
* Context-sensual helper for special characters
* Possibility to import and export the settings
* Option for disabling the confirmation request when inserting a saved expression
* Display of the flags of saved expressions in the options
* Added explanations for all options in the options dialog
* Added translation: Hungarian (thanks to Zsolt)

Changes:
* Improved bracket interpretation including overwriting of brackets in case there is a corresponding bracket
* Changed display of option tabs to Firefox' standard preferences window look
* Different highlight levels each including text and background color replacing the former text and background color options
* Replaced saved regular expressions drop-down list and "Save..." button by an options menu including an item for the preferences
* Updated translations: German, English, French, Spanish, Portuguese and Russian (thanks to Laurent, Carla, Aline and Roman)
* Added supporting people to about dialog
* Minor display changes in options and about dialog
* Firefox 3.7a2pre compatibility

Bugfixes:
* Fixed Test button in main dialog, that wasn't enabled in case "Update while writing" was deactivated
* Fixed problem, that backreferences couldn't be used several times for the replacement string (thanks to Erica)
* Fixed bug, that prevented an auto-update of the validation in case the search text or the regular expression was pasted via the context menu

## 1.1.6.13 (2009-04-14)
Changes:
* Firefox 3.6a1pre compatibility 

## 1.1.6.12 (2008-07-16)
New Features:
* Made regular expression field multiline (thanks to Wojtek)

Changes:
* Changed font for all text fields to Courier New for better readability (thanks to Wojtek)
* Changed some texts for better readability (thanks to Laurent)
* Changed activation of global and multiline options in main window to on by default (thanks to Laurent)
* Updated French, Polish and Spanish translation (thanks to Laurent, Wojtek and Carla)

Bugfixes:
* Fixed some minor compatibility bugs with Firefox 3
* Fixed test button, that didn't work in some cases (thanks to Laurent)
* Fixed bug in installer

## 1.1.5.6 (2008-06-17)
New Features:
* Added option to the main window to toggle auto-updating the results
* Added tooltips to every element explaining its function

Changes:
* Changing options in the options dialog now immediately updates the main window
* Added a confirmation request for inserting a saved expression
* Firefox 3.0 compatibility

Bugfixes:
* Fixed setting of special character color to the standard value at first use

## 1.1.3.3 (2008-03-30)
New Features:
* Added option to highlight special characters
* Added translations: French, Portuguese

Changes:
* Rearranged contents of "Display" tab in options dialog

Bugfixes:
* Fixed broken links in about dialog
* Fixed set flags being ignored when inserting a saved expression
* Fixed display of duration

## 1.1 (2008-03-13)
New Features:
* Flags "global" (was always enabled in previous versions) and "multiline" can now be changed
* Backreferences in replace string can now be defined
* Regular expressions can now be saved (extends the predefined expressions list; includes options to manage saved regular expressions in the options dialog)
* Added options for displaying line breaks, spaces and tabs
* Added Statusbar showing execution duration and match count of the regular expression
* Added Spanish translation
* Firefox 3.0b4 compatibility

Changes:
* Moved options for text and background color of matches to new tab "Display"
* Removed predefined regular expressions "Name", "Zipcode" and "Street", because they were country specific
* Logo redesigned including new cooler abbreviation "RExT" :-)

Bugfixes:
* Scrollbars for results panel are now displayed
* Error corrected, that was caused by a slash at the end of an expression
* Empty regular expressions now can't be copied anymore

## 1.0.8.9 (2007-02-07)
New Features:
* Set up a website for the plugin (see the link in the about dialog)

Bugfixes:
* Fixed error related to the Czech translation under Unix file systems (thanks to Kristian)

## 1.0.7.8 (2006-11-05)
New Features:
* Replace option
* Reset option for preferences
* Added predefined expressions "IP" and "Link"
* Added translations: Czech, Chinese, Dutch, Polish, Russian

Changes:
* Firefox 2.0 compatibility
* Redesigned "About" dialog and some smaller things
* Smarter auto-closing of brackets 

## 1.0.3.5 (2006-02-21)
New Features:
* Surrounding slashes are recognized (Thanks to dd for "Adblock's regular expressions"!)
* Window made resizable
* New predefined expressions "Email" and "URL" added
* Internal code optimized

Bugfixes:
* Result box now displays line breaks correctly

## 1.0.3 (2006-02-15)
Bugfixes:
* Loading error fixed
* Setting default values on first start
* Predefined Expression "Street" changed

## 1.0 (2006-02-14)
Initial version
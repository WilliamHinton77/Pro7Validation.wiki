# Pro7Validation
Pro7Validation is used to validate files in the **ThisWeek** directory (Files that are only needed for this week).

It does the following validations:
* Check for .pro files in the ThisWeek directory, they should not be in this directory.
* Check Calendar for todays entries, for example: we expect a 10:55 entry, warn if there is an entry during the service time.
* Check for .proBundle files in the ThisWeek directory, do they have a corresponding .pro file in one of the libraries.
* Check for .pptx files in the ThisWeek directory, do they have a corresponding .pro in a library or an mp4 or directory in the ThisWeek directory
* Check for stray files (pptx or proBundle) in the ThisWeek subdirectories
Some of the options can overridden thru the command line or the cfg file.
From a command prompt run the following command to see the current values and possible options:
Pro7Validation -i -h

### User overridable values
Value Name:	Command Argument "Config (cfg) Name"	Default

***

* CalRange:	-r 	"n/a"	today,sunday
* DateTimeFormat:	-t 	"n/a"	%a %m/%d/%Y at %I:%M:%S %p
* Debug:	-d or --debug	"n/a"	
* ErrorRange:	-e 	"CalErrorRange"	sunT11-00-01/sunT12-30-00
* ExpectCalEntry:	--expect-cal-entry 	"ExpectCalEntry"	sunT10-55-00
* ExpectedRange:	-x 	"CalExpectedRange"	sunT10-00-00/sunT11-00-00
* ExpectImportedFiles:	--expect-imported-file-names	"ExpectImportedFileNames"	"Timed Slides","Service Slides","Announcements? Video"
* Help:	-h or --help	"n/a"	
* NoStatus:	-n	"n/a"	
* PrintInfo:	-i	"n/a"	
* Pro7BaseDir:	-p 	"Base"	
* ReportType:	--report-type 	"ReportType"	hta
* ThisWeekDir:	-w	"ThisWeekDir"	<userbase>\Media\ThisWeek
* UserBinDir:	-b	"n/a"	
* Version:	-v	"n/a"	
* ZipExe:	-z or --zip-exe	"n/a"	C:\\PROGRA~1\\7-ZIP\\7z.exe


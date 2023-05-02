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
#### Command Line only
Value Name:	Command Argument with Default value

***

* DateTimeFormat:	-t 	%a %m/%d/%Y at %I:%M:%S %p
* Debug:	-d or --debug	
* Help:	-h or --help	
* NoStatus:	-n	
* PrintInfo:	-i	
* UserBinDir:	-b	
* Version:	-v	
#### Command Line or Configuration File
Config (cfg) Name:	Command Argument with Default value
***

* Base [the Pro7BaseDir]:	-p 	userProfile\Documents\ProPresenter
* CalErrorRange:	-e 	sunT11-00-01/sunT12-30-00
* CalExpectedRange:	-x 	sunT10-00-00/sunT11-00-00
* CalReportRange:	-r 	today,sunday
* CalRequiredEntries:	--cal-required-entries	sunT10-55-00
* ExpectImportedFileNames:	--expect-imported-file-names	Timed Slides;Service Slides;Announcements? Video
* ReportType:	--report-type 	hta
* ThisWeekDir:	-w	userbase\Media\ThisWeek
* ZipExe:	-z or --zip-exe	C:\\PROGRA~1\\7-ZIP\\7z.exe

# Sample Validation Report
![image](https://user-images.githubusercontent.com/127990474/235655989-69dd333c-3cab-4449-b362-3c8362a8f672.png)

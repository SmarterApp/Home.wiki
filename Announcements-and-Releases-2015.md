#### 2015-Dec-09 (SPECIAL RELEASE)
`R01.00.73-20151209` - In this release, dependencies on the deprecated projects "tdsloadtestlib_release" and "tdsloadtester_release" in TDS([Proctor](https://github.com/SmarterApp/Proctor)) and [SharedMultijar](https://github.com/SmarterApp/SharedMultijar) have been removed.

|Key|Summary|Components Affected|
|---|---|---|
|SB-1434|TDS: remove unnecessary dependency on deprecated project tdsloadtestlib and tdsloadtester|TDS(Proctor), TDS(Student), TDS DLL, TDS Load Tester|

#### 2015-Nov-11 (SPECIAL RELEASE)
`R01.00.72-20151111` - This release contains important bug fixes in [ART](https://github.com/SmarterApp/ART), related to the earlier R71 release. This fixes some ART Student Package XML tag name mismatches, as well as handling an student package export exception that occurs when a student has no accommodations. This release also includes an update to the Deployment Guide to explain the process of validating and uploading the Accommodations XML document (see [Administrative](https://github.com/SmarterApp/Administrative)).

|Key|Summary|Components Affected|
|---|---|---|
|SB-1432|ART Student Package XML mismatch tag names with TDS, plus NPE|Admin and Reg Tools (ART)|

#### 2015-Nov-06 (SPECIAL RELEASE)
`R01.00.71-20151106` - This release contains multiple bug fixes and enhancements for [ART](https://github.com/SmarterApp/ART), which now gains flexible configuration of Accommodations and Designated Supports, as well as other improvements to the Create/Modify Student interface. Additionally, there are POM Dependency version updates for [Test Authoring](https://github.com/SmarterApp/TestAuthoring) and [TSB](https://github.com/SmarterApp/TestSpecBank), as well as an update to the Deployment Guide (see [Administrative](https://github.com/SmarterApp/Administrative)).

|Key|Summary|Components Affected|
|---|---|---|
|SB-1403|Flexible Accommodations and Designated Supports (Task Order 10)|Admin and Reg Tools (ART)|
|SB-1324|C/M Students Incorrect error messages for Alternate SSID|Admin and Reg Tools (ART)|
|SB-1421|Upload Institutions, Users and Students : Uploading of 'DesignatedSupportsandAccommodations' throws an error message for a state written in lowercase|Admin and Reg Tools (ART)|
|SB-1429|When modifying SSID for a student, the user is unable to save the change|Admin and Reg Tools (ART)|
|SB-1430|Create/Modify Students/Users: Sorting functionality is not working for any of the columns|Admin and Reg Tools (ART)|
|SB-1431|ART Accommodations Validator is giving wrong validation when assigning a default selection to Single Select Resource|Admin and Reg Tools (ART)|

#### 2015-Nov-06 (SPECIAL RELEASE)
`R01.00.70-20151106` - This release contains minor updates to TIS, with an updated IAB configuration file. Additionally, there are POM Dependency version updates for [Test Authoring](https://github.com/SmarterApp/TestAuthoring) and [TSB](https://github.com/SmarterApp/TestSpecBank)

|Key|Summary|Components Affected|
|---|---|---|
|SB-1428|Add IAB configs to repository and rename config files for clarity|Test Integration (TIS)|

#### 2015-Oct-21 (SPECIAL RELEASE)
`R01.00.69-20151021` - This release contains multiple bug fixes in:

1. [ART](https://github.com/SmarterApp/ART)
2. [TDSDLL](https://github.com/SmarterApp/TDSDLL)
3. Dependency version updates on [Test Authoring](https://github.com/SmarterApp/TestAuthoring)
4. [TSB](https://github.com/SmarterApp/TestSpecBank)

|Key|Summary|Components Affected|
|---|---|---|
|SB-1410|Student registration extract format mismatch issues|Admin and Reg Tools (ART)|
|SB-1419|Student registration extract format for de-identified data is missing ExternalSSID|Admin and Reg Tools (ART)|
|SB-1420|Fix Configs data script to be compatible with new table structure released thru SB-1277|TDSDLL|

#### 2015-Sep-24 (SPECIAL RELEASE)
`R01.00.68-20150924` - This release contains corrections in the itembank test package loader stored procedures in [TDSDLL](https://github.com/SmarterApp/TDSDLL).

|Key|Summary|Components Affected|
|---|---|---|
|SB-1412|Fix Incorrect Version of Test Package Loader Code|TDSDLL|

#### 2015-Sep-18 (SPECIAL RELEASE)
`R01.00.67-20150918` - This release has fixes for dependency version conflicts.

1. [Test Authoring](https://github.com/SmarterApp/TestAuthoring)
2. [ART](https://github.com/SmarterApp/ART) repositories have a fix for a build dependency conflict with
3. [TSB](https://github.com/SmarterApp/TestSpecBank) (testspecbank-client)
4. TDS ([Student](https://github.com/SmarterApp/Student)) has a fix for IRIS dependency conflict with student release version.

#### 2015-Sep-04 (SPECIAL RELEASE)
`R01.00.66-20150904` - This release has the multiple bug fixes.

1. [Test Authoring](https://github.com/SmarterApp/TestAuthoring) has a fix for a build dependency conflict with testspecbank-client
2. [TSB](https://github.com/SmarterApp/TestSpecBank) has a fix for a similar package build failure
3. [TDSDLL](https://github.com/SmarterApp/TDSDLL) has an update for the itembank loader stored procedure
4. TDS ([Student](https://github.com/SmarterApp/Student)) has a cosmetic fix for a header overlap. The following are the bug fixes on TDS DLL and Student:

|Key|Summary|Components Affected|
|---|---|---|
|SB-1401|Ensure obsolete test data is cleaned-up when loading new test package|TDS DLL|
|SB-1408|TDS: Practice Tests: Header of the page overlapping item|TDS (Student)|

#### 2015-Aug-14 (SPECIAL RELEASE)
`R01.00.65-20150814` - This release contains updated README.md file and following code updates in [TIS](https://github.com/SmarterApp/TestIntegrationSystem).

1. Modified TISExtender.ShouldScore method to only score the test if it's not a reset and there are no items that need scoring (operational, selected, not dropped, not marked as notForScoring)
2. Changed the way assessmentVersion value is derived for combo tests. It will now be an ordered, pipe-delimited string of the assessmentVersion values from all components currently included in the combo.
3. Added sample Summative test configuration to \TDSQAService\OSS.TIS\SQL\TISDB\2_Configuration.sql. Includes project mapping and combo mapping. Does not include project settings.

#### 2015-Aug-10 (SPECIAL RELEASE)
`R01.00.64-20150810` - This release contains two changes in [ART](https://github.com/SmarterApp/ART)

1. Change data warehouse student registration extract field ResponsibleInstitutionIdentifier to ResponsibleSchoolldentifier
2. Upload Accommodations fix.

|Key|Summary|Components Affected|
|---|---|---|
|SB-1189|ART Upload Accommodations: Invalid value error messages displayed for correct values for Accommodation upload|Admin and Reg Tools (ART)|
|SB-1404|ART: Need to change data warehouse student registration CSV extract file output field ResponsibleInstitutionIdentifier to ResponsibleSchoolldentifier|Admin and Reg Tools (ART)|

#### 2015-Aug-05 (SPECIAL RELEASE)
`R01.00.63-20150805` - This release contains multiple bug fixes in

1. [ART](https://github.com/SmarterApp/ART)
2. TDS ([Student](https://github.com/SmarterApp/Student))
3. [Itemrenderer](https://github.com/SmarterApp/ItemRenderer)
4. [TDSDLL](https://github.com/SmarterApp/TDSDLL)

Major new features are initial support for UAAG in ART, and ART support for upload of multivalued attributes. Many cosmetic TDS Student enhancements are also included. The following are the features implemented and bugs fixed since the last release:

|Key|Summary|Components Affected|
|---|---|---|
|SB-1237|ART accommodation file uploads should be enhanced to support multivalued attributes|Admin and Reg Tools (ART)|
|SB-1331|New NEDS and NEA codes and labels requested by Smarter Balanced (UAAG)|Admin and Reg Tools (ART)|
|SB-1397|New NEDS codes requested by Smarter Balanced for TDS|TDS (Proctor)|
|SB-1373|TDS Practice Test There are discrepancies seen between proprietary and OSS practice test|TDS (Proctor)|
|SB-350|Spanish test "Settings" Page and "Is this your test" page are appearing in English language|TDS (Student)|
|SB-1167|TDS Volume icon appears for presentations in Tests but has no functionality|TDS (Student)|
|SB-1393|TDS Practice Tests The audio button for audio glossaries is not working as expected|TDS (Student)|
|SB-1395|TDS Practice Tests When language is selected as Braille the space between the two sentences (or lines or sometimes between formulas and text in one line) in an item is less than it is displayed in proprietary|TDS (Student)|
|SB-1399|TDS Practice Tests G7 Math Performance Task is not working|TDS (Student)|
|SB-1400|TDS Practice Test There are changes in setting which should be implemented|TDS (Student)|

#### 2015-Jul-24 (SPECIAL RELEASE)
`R01.00.62-20150724` - This release contains a script for loading externally-authored Test Registration packages into TSB (for further loading into ART), as well as an updated Deployment Guide, all in the [Administrative](https://github.com/SmarterApp/Administrative) repository. Additionally, a release of the [TSB](https://github.com/SmarterApp/TestSpecBank) repository is provided to account for the updated README.

#### 2015-Jul-15 (SPECIAL RELEASE)
`R01.00.61-20150715` - This release contains multiple bug fixes in

1. [ART](https://github.com/SmarterApp/ART)
2. TDS ([Student](https://github.com/SmarterApp/Student))
3. TDS ([Proctor](https://github.com/SmarterApp/Proctor))
4. [THSS](https://github.com/SmarterApp/THSS)
5. [Itemrenderer](https://github.com/SmarterApp/ItemRenderer)
6. [TDSDLL](https://github.com/SmarterApp/TDSDLL)
7. [SharedMultijar](https://github.com/SmarterApp/SharedMultijar)

The following are the features implemented and bugs fixed since the last release:

|Key|Summary|Components Affected|
|---|---|---|
|SB-982|ART: Add/ Modify schedule information: The no of scheduled students displayed within the schedule summary is incorrect|Admin and Reg Tools (ART)|
|SB-1379|ART: Add/Modify Schedule Results: The user information is not displayed correctly within the schedule if time periods are not entered|Admin and Reg Tools (ART)|
|SB-1380|ART: Add/ Modify Schedule Results: The choose seat functionality within edit schedule summary is not working correctly|Admin and Reg Tools (ART)|
|SB-1381|ART: Add/ Modify Schedule Results The Institution and District level user when creates a schedule, the schedule results are not showing up|Admin and Reg Tools (ART)|
|SB-1376|ART: Add/Modify schedule information Not able to add schedule rules within edit schedule information|Admin and Reg Tools (ART)|
|SB-1218|ART: Add/Modify Assessment Info The date changes to one day back when using any operators for Implicit Eligibility|Admin and Reg Tools (ART)|
|SB-1232|ART: Add/ Modify Schedule Information The state level user is able to see the tests from other states when Type is selected as "Assessment" within schedule rules|Admin and Reg Tools (ART)|
|SB-1233|ART: Add/Modify Schedule results The edit schedule summary displays incorrect Scheduled and available seats|Admin and Reg Tools (ART)|
|SB-1234|ART: Add/Modify Schedule results While adding a student, the entry grade level drop down does not work properly|Admin and Reg Tools (ART)|
|SB-1343|NumberFormatException while publishing the Content with blank maxChoices value|Content Uploader, Item Renderer|
|SB-1120|ItemRenderer: Broken support for closed captioning (VTT file)|Item Renderer|
|SB-1327|IRIS crashes on certain inputs|IRiS (Student.library), TeacherHandScoreSys|
|SB-792|TDS When TA proctor ends session by clicking on Stop Session, the student gets wrong error message|TDS(Student)|
|SB-1029|TDS: Unable to play ASL videos on Windows (Chrome browser) and MacOS|TDS(Student)|
|SB-1084|TDS Student: When test is paused by TA, student gets a wrong message|TDS(Student)|
|SB-1350|TDS Student: Update Diagnostics page|TDS(Student)|
|SB-1353|TDS Student: Error content loading due to an invalid server certificate|TDS(Student)|
|SB-1364|TDS Student: Print Page outputs a blank page|TDS(Student)|
|SB-1377|TDS Student Front End: Sound setting sliders are not working|TDS(student)|
|SB-1245|Integrate Dictionary tool for the student|TDS(Student)|
|SB-1372|TDS (Proctor) : Proctor : System displays 2 windows for Proctor Timeout|TDS(Proctor)|
|SB-1374|THSS: Update to latest version|TeacherHandScoreSys|

#### 2015-Jul-10 (SPECIAL RELEASE)
`R01.00.60-20150710` - In this release, five new projects have been made public, and an updated Deployment Guide has been released.

1. [Mobile Secure Browser-Chrome](https://github.com/SmarterApp/MobileSecureBrowser-Chrome)
2. [Mobile Secure Browser-iOS](https://github.com/SmarterApp/MobileSecureBrowser-iOS)
3. [Computer Adaptive Testing Simulator](https://github.com/SmarterApp/CAT)
4. [Dictionary](https://github.com/SmarterApp/Dictionary)
5. [Administrative](https://github.com/SmarterApp/Administrative) contains the updated Guide, with updated sections on Dictionary, Student Report Processor, and CAT Simulator sections.

The new repositories' details are documented in the README file.

#### 2015-Jul-02 (SPECIAL RELEASE)
`R01.00.59-20150702` - This release's major features relate to web accessibility, specifically support for WCAG 2.0 in the TDS Student application. Furthermore it contains multiple bug fixes in

1. [TDSDLL](https://github.com/SmarterApp/TDSDLL)
2. [SharedMultijar](https://github.com/SmarterApp/SharedMultijar)
3. [Itemrenderer](https://github.com/SmarterApp/Itemrenderer)
4. [Itemselection](https://github.com/SmarterApp/ItemSelection)
5. TDS ([Student](https://github.com/SmarterApp/Student)).

The following are the features implemented and bugs fixed since the previous release:

|Key|Summary|Components Affected|
|---|---|---|
|SB-310|Student session was not paused after TA browser was abruptly closed by power shutdown or closed from task manager|TDS(Student)|
|SB-664|Braille: As a Guest user, many buttons / select dropdowns, are either not clickable or not selectable|TDS(Student)|
|SB-1054|Braille: JAWS is out of sync with 'Test Instructions and Help' page|TDS(Student)|
|SB-1055|Braille: After answering the EQ item, tester couldn't tab over the menu buttons|TDS(Student)|
|SB-1108|Print Icon option is not displayed inside test for Emboss|TDS(Student)|
|SB-1258|Braille: 'Enter' key not working for few buttons on different pages in Braille test|TDS(Student)|
|SB-1320|Student login page is partially displayed|TDS(Student)|
|SB-1333|Updated Student Front End code for Accessibility features|TDS(Student)|
|SB-1340|Front End: Sound setting sliders are not visible|TDS(Student)|
|SB-1342|Front End: Pausing test when at review mode is not functional|TDS(Student)|
|SB-1352|Front End: Mark review flap is not functional|TDS(Student)|
|SB-1359|MS items behave like MC items|TDS(Student)|
|SB-1362|No voice is heard when clicking on TTS green button.|TDS(Student)|
|SB-1346|Eliminate tricycle image from Student and Proctor|TDS(Student)|
|SB-1291|Improve performance under load|TDS (Proctor),TDS (Student)|
|SB-1360|Add license headers to student and blackbox javascript files|Item Renderer, TDS (Student)|
|SB-685|TA Proctor does not time out after 20 mins|TDS (proctor)|

#### 2015-Jun-25 (SPECIAL RELEASE)
`R01.00.58-20150625` - This release contains multiple bug fixes in

1. [ART](https://github.com/SmarterApp/ART)
2. TDS ([Student](https://github.com/SmarterApp/Student))
3. [TIS](https://github.com/SmarterApp/TIS)

The following are the features implemented and bugs fixed since the last release

|Key|Summary|Components Affected|
|---|---|---|
|SB-996|ART participation Reports The Opted out functionality is not working as expected|Admin and Reg Tools (ART)|
|SB-1095|ART Participation Reports is completely broken|Admin and Reg Tools (ART)|
|SB-1118|NCES IDs should permit letters|Admin and Reg Tools (ART)|
|SB-1153|ART Participation Report The total no. of students displayed within the participation report does not match the total no. of students displayed within create/modify students|Admin and Reg Tools (ART)|
|SB-1169|ART Add/Modify Students The non-participant option is not available for all the students with "Not started" status|Admin and Reg Tools (ART)|
|SB-1208|ART Create/Modify Students Student is able to view the assessments that he is not eligible for after modifying state|Admin and Reg Tools (ART)|
|SB-1212|Cannot undo non-participant status from the UI|Admin and Reg Tools (ART)|
|SB-1220|ART Add/Modify Assessment Info The Operators change automatically for Implicit Eligibility Rules. (operators like < or>)|Admin and Reg Tools (ART)|
|SB-1221|ART TDS integration The tests with non-participant status do appear at student interface|Admin and Reg Tools (ART)|
|SB-1346|Eliminate tricycle image from Student and Proctor|TDS (Student, Proctor)|
|SB-1347|ART Participation Reports The participation report is broken for group of districts and group of Institutions.|Admin and Reg Tools (ART)|
|SB-1348|ART Participation report More than one opportunity when selected in participation report do not show the correct results for summary and detail report|Admin and Reg Tools (ART)|
|SB-1349|ART Participation Report The test name drop down within the summary and detail section is blank for newly created users.|Admin and Reg Tools (ART)|
|SB-1354|Loading Test Configs into Teacher Integration System|Test Integration System|

#### 2015-Jun-05 (SPECIAL RELEASE)
`R01.00.57-20150605` - This release contains bug fixes in

1. [TDSDLL](https://github.com/SmarterApp/TDSDLL), which fixes a report processor issue
2. TDS ([Student](https://github.com/SmarterApp/Student))
3. [ItemScoring](https://github.com/SmarterApp/ItemScoring) which gives TIS the ability to score un-scored MC/MS items.

|Key|Summary|Components Affected|
|---|---|---|
|SB-1330|Ampersand in institution title is breaking Student Report Processor|Student Report Processor|
|SB-1328|Un-scored MC/MS items need to be able to be post-scored by TIS|Item Scoring|

#### 2015-May-29 (SPECIAL RELEASE)
`R01.00.56-20150529` - This release contains multiple bug fixes in:

1. [ART](https://github.com/SmarterApp/ART)
2. [TIB](https://github.com/SmarterApp/TestItemBank)
3. [Itemrenderer](https://github.com/SmarterApp/ItemRenderer)
4. [TDSDLL](https://github.com/SmarterApp/TDSDLL)
5. [Itemscoring](https://github.com/SmarterApp/ItemScoring)
6. [Studentreportprocessor](https://github.com/SmarterApp/Studentreportprocessor)
7. [TIS](https://github.com/SmarterApp/TIS)
8. TDS ([PROCTOR](https://github.com/SmarterApp/Proctor))
9. [OPENAM12](https://github.com/SmarterApp/OpenAM)
10. [Sharedcode](https://github.com/SmarterApp/Sharedcode)

The following are the features implemented and bugs fixed since the last release

|Key|Summary|Components Affected|
|---|---|---|
|SB-1314|ART C/M Students Character limit for Other accommodation should be 90|Admin and Reg Tools (ART)|
|SB-736|Jurisdictional Behavior for Users Still Broken|Admin and Reg Tools (ART)|
|SB-978|ART C/M Students Unknown Application Error|Admin and Reg Tools (ART)|
|SB-1321|Iris sample page has 404 error code for webaudio-worker.js|IRiS (Student.library), Item Renderer|
|SB-1269|Item scoring can return incorrect results under certain error conditions|Item Scoring|
|SB-1308|Remove instances of ETS/SB Help Desk contact info from source and production|OpenAM|
|SB-1318|Need to populate assessmentType, academicYear, assessmentVersion into the TDS XML|Student Report Processor, TDS DLL|
|SB-1326|Incorrect date format for birthdate in TRT XML|TDS DLL, Student Report Processor|
|SB-1309|Queue processing is not progressing in StudentReportProcessor in some cases|Student Report Processor|
|SB-1311|intendedgrade, mingrade, maxgrade should not be required for stimuli|Test Item Bank|
|SB-1281|Show Other Accommodation in Proctor Interface|TDS (Proctor)|

#### 2015-May-13 (SPECIAL RELEASE)
`R01.00.55-20150513` - This release contains multiple bug fixes in:

1. [ART](https://github.com/SmarterApp/ART)
2. TDS ([Student](https://github.com/SmarterApp/Student))
3. [Itemrenderer](https://github.com/SmarterApp/Itemrenderer)
4. [TDSDLL](https://github.com/SmarterApp/TDSDLL)

|Key|Summary|Components Affected|
|---|---|---|
|SB-1001|Slow response time for Load test|Admin and Reg Tools (ART)|
|SB-736|Jurisdictional Behavior for Users Still Broken|Admin and Reg Tools (ART)|
|SB-1003|ART Upload users Email case sensitivity|Admin and Reg Tools (ART)|
|SB-1139|Add Entity name to ART REST API for users|Admin and Reg Tools (ART)|
|SB-515|ART Data in filter fields allow viewing of other tenant's data|Admin and Reg Tools (ART)|
|SB-829|ART Allow user to add role if the logged in user is at one level of the hierarchy that the role is assignable to. Don't allow it for levels above|Admin and Reg Tools (ART)|
|SB-1189|ART Upload Accommodations Invalid value error messages displayed for correct values for Accommodation upload|Admin and Reg Tools (ART)|
|SB-1256|Certain accommodation values have specified default values but those defaults are not set in ART|Admin and Reg Tools (ART)|
|SB-145|"Other" field in Accommodation Template allows spaces, dashes and periods|Admin and Reg Tools (ART)|
|SB-1301|TDS Proctor - Word List/Translation in Proctor interface is displayed incorrectly for English Language selected in ART|Admin and Reg Tools (ART)|
|SB-1286|TDS Student Features/Tools - Tutorial window displays error on all platforms except iPad|TDS (Student)|
|SB-1287|TDS Student - "Pause/Resume Speaking" option/feature should not be displayed in Mobile devices (iPad/Android)|TDS (Student)|
|SB-1181|TDS No voice pack enabled for TTS check in Diagnostic Page|TDS (Student)|

#### 2015-May-04 (SPECIAL RELEASE)
`R01.00.54-20150504` - This release contains the bug fixes for sample page reload in IRIS-Student

|Key|Summary|Components Affected|
|---|---|---|
|SB-1279|In iris sample page same item can not be loaded second time without refreshing page|IRiS (Student.library)|

#### 2015-May-02 (SPECIAL RELEASE)
`R01.00.53-20150502` - This release contains multiple bug fixes in:

1. [ART](https://github.com/SmarterApp/ART)
2. [Itemscoring](https://github.com/SmarterApp/Itemscoring)
3. [SharedMultijar](https://github.com/SmarterApp/SharedMultijar)
4. [TDSDLL](https://github.com/SmarterApp/TDSDLL)
5. [Studentreportprocessor](https://github.com/SmarterApp/Studentreportprocessor)

Changes are documented in the associated README files. The following are the features implemented and bugs fixed since the last release.

|Key|Summary|Components Affected|
|---|---|---|
|SB-1269|Item scoring can return incorrect results under certain error conditions|ItemScoring|
|SB-1285|Change loggers for TrClient to Debug from Info|SharedMultijar|
|SB-1266|connection pool in StudentReportProcessor is not configured properly|Student Report Processor|
|SB-1288|Special characters in reporting XML throwing 400 Bad Request|Student Report Processor, TDS DLL|
|SB-1276|_ActiveOpps_FN should be called once in every 10 minutes|TDSDLL|
|SB-1282|Keep only one record for student or proctor in package tables|TDS DLL|
|SB-1289|testKeyAccoms Temporary table is not being dropped explicitly|TDS DLL|
|SB-1280|TDS Review page not displaying options in dropdown|TDS (Student)|
|SB-1293|ART-TDS Certain accommodations are not reflected in TDS interface but are reflected in XML file|TDS (Proctor)|

#### 2015-Apr-24 (SPECIAL RELEASE)
`R01.00.52-20150424` - This release contains multiple bug fixes in: 1) ART 2) TDS (Student) 3) TDS (Proctor) 4)Itemscoring 5) Itemrenderer 6) ContentUploader 7) SharedMultijar and 8) TDSDLL. Changes are documented in the associated README files. The following are the features implemented and bugs fixed since the last release.
Key	Summary	Components Affected
SB-1256	Certain accommodation values have specified default values but those defaults are not set in ART	Admin and Reg Tools (ART)
SB-1259	ART New Functionality: Disallow users with no roles	Admin and Reg Tools (ART)
SB-1267	ART-TDS Not able to login with a student in TDS. It gives message "SSID not entered correctly"	Admin and Reg Tools (ART)
SB-1271	ART-TDS The test grade 7 ELA and Math CAT test does not become eligible for the students if the eligibility rule is set to "explicit"	Admin and Reg Tools (ART)
SB-1272	ContentUploader context initialization failed with iEncryption error	Content Uploader
SB-1182	ContentUploader:Client name should be configurable	Content Uploader
SB-1183	ContentUploader : Invalid item-render version	Content Uploader
SB-1252	Enable loggers for Itemscoring	Item Scoring
SB-1275	Duplicate class BlackBoxRequestHandler in Iris and Student.Library	IRIS (Student.library)
SB-1260	TDS Student Features/Tools - Streamlined mode functionality is not working	TDS (Student)
SB-1263	TDS TTS is not working with option "Stimuli"	TDS (Student)
SB-1116	TDS student: Context menu displays a non-meaningful text	TDS (Student)
SB-366	TDS(Student Guest)/Language:Spanish test: 'Test Instructions and Help' page is displayed in English	TDS (Student)
SB-1040	TDS TA Interface Print Request not implemented	TDS (Proctor), TDS (Student)
SB-1277	Other Accommodation - showing up in proctor interface and error on update	TDSDLL
SB-1270	TDS Approved Requests Showing blank page instead of approved request information	TDS (Proctor)

#### 2015-Apr-21 (SPECIAL RELEASE)
`R01.00.51-20150421` -This release contains code for reducing execution time for queries in AA_GetSegment2_SP and AA_SIM_GetSegment2_SP in TDSDLL.
Key	Summary	Components Affected
SB-1278	High Execution time during load testing for queries in AA_GetSegment2_SP and AA_SIM_GetSegment2_SP methods	TDS DLL

#### 2015-Apr-20 (SPECIAL RELEASE)
`R01.00.50-20150420` - This release contains the bug fixes for Missing Index performance problems and _ActiveOpps_FN active student calls in TDSDLL.
Key	Summary	Components Affected
SB-1273	Missing Index - causing performance problem on TestForm selection	TDS DLL
SB-1274	_ActiveOpps_FN is being called every time a student logs in	TDS DLL

#### 2015-Apr-17 (SPECIAL RELEASE)
`R01.00.49-20150417` - This release corrects missed stored procedure files in TDSDLL from the previous release (R01.00.48-20150416).
Key	Summary	Components Affected
SB-1255	Proctor Administrative Procedures	TDS (Proctor), TDS (Student)

#### 2015-Apr-16 (SPECIAL RELEASE)
`R01.00.48-20150416` - This release contains 1) First release of the openAM v12 source code repository. Please see the overview page, design and installation documents for information. 2) Update to TDSDLL which defines several administrative procedures for Proctors to be able to modify/edit student test opportunities under special circumstances. 3) Update to Administrative repository with several corrections and updates to dependency tables related to ItemScoring in Section 6 of the Deployment Guide.
Key	Summary	Components Affected
SB-1255	Proctor Administrative Procedures	TDS (Proctor), TDS (Student)

#### 2015-Apr-11 (SPECIAL RELEASE)
`R01.00.47-20150411` - This release contains bug fixes in TDSDLL, which fixes the Incorrect testform cohort loaded for fixed form test with multiple forms.
Key	Summary	Components Affected
SB-1264	Incorrect testform cohort loaded for fixed form test with multiple forms	TDS (Student), TDS DLL

#### 2015-Apr-10 (SPECIAL RELEASE)
`R01.00.46-20150410` - This release contains bug fixes in TDSDLL, which fixes the crashed student tests.
Key	Summary	Components Affected
SB-1262	Crashing Student test does not show Resume option	TDS (Proctor), TDS (Student), TDS DLL

#### 2015-Apr-06 (SPECIAL RELEASE)
`R01.00.45-20150406` - This release contains multiple bug fixes in: ART and TDSDLL. The following are the features implemented and bugs fixed since the last release.
Key	Summary	Components Affected
SB-1243	Add additional PrintOnDemand options	Admin and Reg Tools (ART)
SB-1235	ART C/M Student User should be able to select several options for Non-Embedded Designated Supports and Non-Embedded Accommodations	Admin and Reg Tools (ART)
SB-1217	District-level users cannot add Students because State Abbreviation menu is unpopulated	Admin and Reg Tools (ART)
SB-1238	TDS Add Proctor support for multiple values for Non-Embedded Designated Supports and Accommodations	TDS (Proctor), TDSDLL
SB-1254	Implement Other accommodation in TDS	TDS DLL

#### 2015-Apr-02 (SPECIAL RELEASE)
`R01.00.44-20150402` - This release contains bug fixes in: 1) Itemrenderer for plus signs showing in questions for some items when TTS (Text to Speech) mode is enabled; and 2) TIS which has a fix for missing parameters for Adaptive Algorithm test packages.
Key	Summary	Components Affected
SB-1080	Plus signs showing in questions for some items when TTS mode is enabled	TDS (Student)
SB-1249	Missing values for adaptive algorithm parameter	Test Integration, Test Scoring

#### 2015-Mar-31 (SPECIAL RELEASE)
`R01.00.43-20150331` - This release contains an enhancement to TDS/Itemscoring. Allows Program management configuration of callback URL. Add this attribute to Student configuration itemScoring.callbackUrl=http://studenturl:<<port_number>>/student/ItemScoringCallback.axd
Key	Summary	Components Affected
SB-1251	Itemscoring callbackurl should be configured from progman	TDS (Student)

#### 2015-Mar-30 (SPECIAL RELEASE)
`R01.00.42-20150330` - This release contains bug fixes in TDS (Student) and TDSDLL repositories for parsing errors while scoring the items.
Key	Summary	Components Affected
SB-1247	Some of the items are not getting scored and giving parsing errors after SB1244 fix	TDS (Student)

#### 2015-Mar-29 (SPECIAL RELEASE)
`R01.00.41-20150329` - This release contains bug fixes for: 1) TDS (Student), which fixes the test termination issue in ELA test when the answer has special character like backslash ('\'). 2) TDSDLL which has fix for resume the paused test issue.
Key	Summary	Components Affected
SB-1244	Back slash '\' in Item response breaks application	TDS (Student)
SB-1246	Student can not open last paused opportunity	TDS (Student)

#### 2015-Mar-27 (SPECIAL RELEASE)
`R01.00.40-20150327` - This release contains these TDS (Student) bug fixes: 1. Cell input validation in front end, more specifically in Shared-blackbox (Itemrenderer) project's Scripts/TableInput/response.js file; 2. Exponent button fix where superscript is acting like subscript. The following parameter changes are required in Program Management's TDS (Proctor) configurations.
Change: datasource.url=jdbc:mysql://DatabaseUrl:Port/session
To: datasource.url=jdbc:mysql://DatabaseUrl:Port/session?useUnicode=yes&characterEncoding=utf8
Key	Summary	Components Affected
SB-1241	Item Renderer, TDS (Student)	TI items not allowing single cell filling, given multiple cells to fill
SB-1239	TDS (Student)	Equation editor showing exponent numbers in wrong position

#### 2015-Mar-26 (SPECIAL RELEASE)
`R01.00.39-20150326` - This release contains a bug fix for TDS (Student), which changes the test completion time display to contain (server-) local date only.
Key	Summary	Components Affected
SB-1240	TDS (Student)	Test completion time is off

#### 2015-Mar-25
`R01.00.38-20150325` - This release contains bug fixes for: tdsdll has DB Code Changes for Test package loader code and ART
Loader bug fix to address the stimulus not being loaded correctly issue.
Moved temporary table from in-memory to disk
Key	Summary	Components Affected
SB-1190	ART Create/Modify Institutions Parent External ID drop down not displaying new district created	Admin and Reg Tools (ART)

#### 2015-Mar-23 (SPECIAL RELEASE)
`R01.00.37-20150323` - This release contains bug fixes for: 1) ItemSelectionShell which fixes the (SB-1224) logic for UnpruneBpElement Method inside PruningStrtegy.java. Removed the else block for pruned parent group and replace with following as we might need to unprune item even if parent group is unpruned. 2) TIS contains the bug fix in the test combination routine that determines the status for a combo test. changes are documented in the README file.
Key	Summary	Components Affected
SB-1224	Find and fix difference between TDS (Student) code and last C# code (additional fix)	TDS (Student)

#### 2015-Mar-21
`R01.00.36-20150321` - This release contains bug fixes for:1) TDS (Student), which fixes the adaptive algorithm test failures. 2) ART contains the fix adds states that are in the tenancy chain of a user for role entity level that are lower than state in the states end point. This fixes State Abbreviation drop down boxes in these pages - Create/Modify Students, Create/Modify Users, Create/Modify StudentGroups, Create/Modify Institutions, Add/Modify Facilities and Add/Modify Schedule Information
Key	Summary	Components Affected
SB-1217	District-level users cannot add Students because State Abbreviation menu is unpopulated	Admin and Reg Tools (ART)
SB-1228	Adaptive algorithm is not working as expected for all the item groups	Item Selection Shell
SB-1224	Find and fix difference between TDS (Student) code and last C# code	TDS (Student)
SB-1206	TDS (Student): cannot take adaptive test, forbidden / unknown error.	TDS (Student)

#### 2015-Mar-17 (SPECIAL RELEASE)
`R01.00.35-20150317` - This release contains bug fixes for: 1) TDS (Student), which fixes the get eligible tests error while taking tests with real student and real session. Changes are documented in the README file; 2) ItemSelectionShell which has partial fix for Forbiden error message when attempting to take an adaptive test as a guest student ; 3) tdsdll. Following are the bug fixes.
Key	Summary	Components Affected
SB-1210	Get Eligible Tests giving error : Tests are not available for this session	TDS (Student)
SB-1214	XML report is not sent to TIS if any of the item scoring status is WAITINGFORMACHINESCORE	Item Scoring, TDS (Student)
SB-1206	TDS (Student): cannot take adaptive test, forbidden / unknown error (Partial Fix)	TDS (Student)

#### 2015-Mar-13 (SPECIAL RELEASE)
`R01.00.34-20150313` - This release includes a single change to SharedMultiJar which fixes the rubric loading issue in situations where the rubric has an extraneous character in the XML prolog due to operating system differences. A single line is changed in a single file.

#### 2015-Mar-12 (SPECIAL RELEASE)
`R01.00.33-20150312` - This release includes these changes: 1) TDS (Student) contains a fix to properly accept items which are passed from the adaptive algorithm; 2) ItemSelectionShell contains a correction to improve performance in a multi-threaded environment; 3) ART contains a change requested by Smarter Balanced where "opt-out" is replaced by "non-participant"; 4) Student and several subcomponents contain build-related corrections related to versioning. The following changes are included in this release:
Key	Summary	Components Affected
SB-1201	Change opt-out	Admin and Reg Tools (ART)
SB-1194	Improve TDS student performance under load (still in progress)	TDS (Student)

#### 2015-Mar-11/12
`R01.00.32-20150311` and R01.00.32-20150312 - This release contains bug fixes for TDS (Student) related to adaptive assessments, as well as performance enhancements in TDSDLL. Additionally, updated Item Scoring, including fully validated EQ and asynchronous scoring, is available. TIS now has a retry interface to item scoring, among other refinements. Following are the bug fixes since last release.
Key	Summary	Components Affected
SB-1206	Cannot take adaptive test, forbidden / unknown error (only partially fixed due to remaining offgrade item issue)	TDS (Student)
SB-1194	Improve TDS student performance under load (still in progress)	TDS (Student)
SB-1174	Student login page has incorrect instructions on entering SSID	TDSDLL

#### 2015-Mar-05 (SPECIAL RELEASE)
`R01.00.31-20150305` - This release contains changes to Shared Multi Jar and Item Scoring. Changes are documented in the README files.

#### 2015-Mar-04
`R01.00.30-20150304` - This release contains some bug fixes on ART and code updates on TIS, changes are documented in the README file. Following are the bug fixes since last release.
Key	Summary	Components Affected
SB-1185	OpenDJ Provisioning script fails to post to protected ART endpoint	Admin and Reg Tools (ART)
SB-1184	Append UUID to the file name being sent to OpenAM	Admin and Reg Tools (ART)
SB-1179	ART Inconsistency between number of users reported in ART and number of users in ART DB	Admin and Reg Tools (ART)

#### 2015-Feb-27 (SPECIAL RELEASE)
`R01.00.29-20150227` - This release contains changes to TIS only and minor changes to Item Scoring. Changes are documented in the README files.

#### 2015-Feb-25
`R01.00.28-20150225` - This release contains some bug fixes on ART, Item Scoring and TDS (Proctor, Student).
Key	Summary	Components Affected
SB-213	C/M Students: Eligibility	Admin and Reg Tools (ART)
SB-1176	Encryption not working after integration with Itemscoring	Item Scoring, TDS (Student)
SB-1177	Do not submit XML Report for Guest student	TDS (Student)
SB-1175	Move EncryptionKey to program management	TDS (Proctor), TDS (Student)

#### 2015-Feb-23 (SPECIAL RELEASE)
`R01.00.27-20150223` - This release contains changes to TIS. Changes are documented in the README files.

#### 2015-Feb-20 (SPECIAL RELEASE)
`R01.00.26-20150220` - This release contains changes to TIS and minor changes to Secure Browser 7.0 only. Changes are documented in the README files.

#### 2015-Feb-18
`R01.00.25-20150218` - This release contains mostly minor fixes and updates. The majority of the changes are in TDS and Student. Additionally, SecureBrowser 6.5 (Linux) has been released.

#### 2015-Feb-13 (SPECIAL RELEASE)
`R01.00.24-20150213` - This release is intended mostly to account for these ART bug fixes:
Key	Summary	Components Affected
SB-1093	ART User upload file won't validate	Admin and Reg Tools (ART)
SB-1172	ART Section 504 enumerated type UNKNOWN/CANNOT REPRODUCE does not follow spec in Student Package creation	Admin and Reg Tools (ART)

#### 2015-Feb-11
`R01.00.23-20150211` - This release comprises numerous TDS (Proctor and Student) and ART bug fixes and enhancements. Additionally, Item Scoring now includes EQ (Equation) item service and integration with Student. TIS changes include better integration with TDS for generating XML reports. THSS changes include cleanup of unused files.
Below is the list of bug fixes since the last release:
Key	Summary	Components Affected
SB-1156	Mismatched user counts for ART in CA	Admin and Reg Tools (ART)
SB-170	Label "Upload Student Eligibility" does not mention Explicit Eligibility	Admin and Reg Tools (ART)
SB-989	ART Upload Student Explicit Eligibility Implicit Error Message	Admin and Reg Tools (ART)
SB-440	TDS Language setting shows both English and Braille English	TDS (Proctor), TDS (Student)
SB-682	TDS TA interface on test settings page- The features selection is appearing twice.	TDS (Proctor)
SB-765	TDS TA interface The test settings on TA are not getting saved for pause and resume.	TDS (Proctor)
SB-717	TDS TA interface The student status is showing up wrong.	TDS (Proctor)
SB-680	TDS TA interface Print Request- At this time TA interface does not implement print request method message is popping up	TDS (Proctor)
SB-716	TDS TA interface After submitting the test on “TA interface” the student status shows “review” mode.	TDS (Proctor)
SB-858	TDS(OSS)Proctor Lookup Advanced Search button is not functional. No search fields are displayed when it's clicked.	TDS (Proctor)
SB-492	TDS (Proctor) IPAD when held horizontally (landscape) does not display approval window for TA	TDS (Proctor)
SB-279	Color choice appear twice in Student interface	TDS (Proctor)
SB-1101	When tester reaches item 16 for ELA grade 7, content loading time takes forever.	TDS (Student)
SB-483	TDSTutorial - for Spanish test, Tutorials are appearing in English Language.	TDS (Student)
SB-309	TDS StudentZoom in/Zoom out is just expanding help guide window not content	TDS (Student)
SB-434	TDS StudentTTS , Color choice and Zoom is not working on Math equations	TDS (Student)
SB-308	TDS StudentNo default item is selected on review page	TDS (Student)
SB-528	TDS Student InUnable to open Context menu using Keyboard Shortcut	TDS (Student)
SB-806	TDS Chrome Book Hot text item- TTS voice is dragging or shaky	TDS (Student)
SB-568	TDS student interface choose setting page- TTS audio adjustments drop down is going out of the box	TDS (Student)
SB-695	TDS student interface Mobile ipad- The navigational tool bar shifts from top to middle of the page.	TDS (Student)
SB-590	TDS student interface Keyboard Shortcuts "Ctrl +/-" are not working.	TDS (Student)
SB-618	TDS student interface Equation item-When zoom in and zoom out:- Buttons or numbers on the EQ item are shifting and coming back	TDS (Student)
SB-589	TDS student interface Chrome book- Keyboard Shortcut "Ctrl +/-" zooms in/out complete page	TDS (Student)
SB-602	TDS student interface CK editor- Tutorial is showing up wrong	TDS (Student)
SB-606	TDS student interface AndroidReview option is not available	TDS (Student)
SB-608	TDS student interface Android CK editor (in reverse contrast)- No able to see what is typed.	TDS (Student)
SB-604	TDS student interface After submitting the tests- The score for all tests is 6/22	TDS (Student)
SB-1022	TDS User unable to log back in after pausing the test. The session ID is put in already and can not to changed to real or guest id.	TDS (Student)
SB-718	TDS Student interface Math test- The line reader is coming on the image	TDS (Student)
SB-768	TDS Student Interface TTS is not reading equations	TDS (Student)
SB-1061	TDS(student): Listen to presentation Audio does not play	TDS (Student)
SB-1027	TDS(Student) new versionEditor: Tester could not select a portion of the text in iPad device..	TDS (Student)
SB-1024	TDS(Student) New version: When entering a value in the text field for EQ item, windows form doesn't adjust accordingly, so the menu stays visible.	TDS (Student)
SB-1056	TDS(Student) Forbidden app is not detected.	TDS (Student)
SB-1063	TDS(Student) EQ item: Fraction's line is not aligned with operators	TDS (Student)
SB-622	TDS(Student) Tutorial: Tutorial windows' Close button, is way up and tutorial window needs to be moved a little bit down.	TDS (Student)
SB-916	TDS(Student) CK editor: When selecting a sentence, 'Speak' option is added to the selection	TDS (Student)
SB-303	TDS(Student) Responses not saved for most questions after resuming from pause	TDS (Student)
SB-294	TDS(Student) Equation Item - The numbers on the screen keyboard shifts when Zoom in and Zoom the page	TDS (Student)
SB-1039	TDS Student Interface TTS Speak selection not working for Android	TDS (Student)
SB-329	TDS (Student) Zoom Level settings are not applied to the equation for a given item in a test	TDS (Student)
SB-323	TDS (Student) Zoom Level Tool not displaying proper font size on "Test Instructions and Help" page	TDS (Student)
SB-293	Student Interface - Student info is now displaying but label for SSID is incorrect	TDS (Student)
SB-359	Scientific Calculator - Not clearing previous answers	TDS (Student)
SB-292	On the Test Instructions Page, the image of the Content "Overview of the Student Testing Site" is missing.	TDS (Student)
SB-316	Highlighting - Math functions not getting highlighted	TDS (Student)
SB-297	Diagnostic Screen - Getting error while trying to test the connection speed.	TDS (Student)
SB-485	Complete pending tools	TDS (Student)
SB-344	Calculator standard Calculator has no label for Sqrt.	TDS (Student)
SB-345	Calculator- In the standard& scientific Calculator “button” without label is present.	TDS (Student)
SB-342	Calculator- In the Basic & standard Calculator instead of “divide” symbol there is “~A.” present.	TDS (Student)
SB-520	Add a UUID for test identification	Test Authoring

#### 2015-Feb-09 (SPECIAL RELEASE)
`R01.00.22-20150209` - This release includes changes to TIS only. Changes are documented in the README file.

#### 2015-Feb-06 (SPECIAL RELEASE)
`R01.00.21-20150206` - This release includes changes to TIS, THSS, Item Scoring, and SharedMultiJar only. Changes are documented in the respective README files.

#### 2015-Feb-04
`R01.00.20-20150204` - This release includes numerous TDS bug fixes and enhancements, including advanced search for Test Admin (proctor) and some performance improvements. This release also introduces the Secure Browser 7.0 source, as well as a significantly updated SBAC Deployment Guide document.
Below is the list of bug fixes since the last release:
Key	Summary	Components Affected
SB-1076	ART View Student Schedule Report The student schedule report pulls Alternate SSID instead of SSID.	Admin and Reg Tools (ART)
SB-996	ART participation Reports The Opted out functionality is not working as expected.	Admin and Reg Tools (ART)
SB-1040	TDS TA Interface Print Request not implemented	TDS (Proctor)
SB-285	TA interface -> Student Lookup is not working	TDS (Proctor)
SB-281	On the TA interface, the Advanced Search tab is not working.	TDS (Proctor)
SB-1075	TDS Student does not timeout in iPad after the configured timeout limit.	TDS (Student)
SB-1072	TDS Item # 13 for Grade 5th- Math is broken on iPad.	TDS (Student)
SB-1064	TDS Student Interface When taking Grade 11 Math test, if a user clicks on the graph for question 7, the square-root symbol pops up on the middle of the page and remains on all pages.	TDS (Student)
SB-1060	TDS Context Menu Settings configuration only works for Grade 11 tests (ELA and MATH)	TDS (Student)
SB-1053	TDS Student Interface When TTS is enabled, it causes some questions to appear differently	TDS (Student)
SB-1038	TDS Presentation for Grade 5 ELA, Items # 22-27 doesn't function properly in iPad.	TDS (Student)
SB-1036	TDS Unable to review previous questions at the end of Grade 6 Math test.	TDS (Student)
SB-1025	TDS Dictionary, Glossary, Thesaurus, Color Choice, Test-To-Speech, Mark for Review, Highlight, Strike through, Print on Request, and Masking not available for student when it has been enabled.	TDS (Student)
SB-1007	TDS Overview of the student testing site does not match with the actual display.	TDS (Student)
SB-1004	TDS When TA approves any test, a warning message is displayed on student interface.	TDS (Student)
SB-809	TDS student interface Equation item- Not able to access on screen keyboard.	TDS (Student)
SB-798	TDS Reviewing answers When a test is paused on the TA side during review, when student performs an action an exception is thrown	TDS (Student)
SB-638	TDS(student)/TTS Audio Adjustment: TTS audio adjustment is OFF, even if it was specifically selected in 'Choose Setting' page'.	TDS (Student)
SB-530	TDS IE10, IE11 and iOSListen to presentation is Disabled	TDS (Student)
SB-479	TDS Hot text Item - Unable to select the response for Braille English Test	TDS (Student)
SB-453	TDS Student "Glossary" option under "Word List" does not work for the student (Grade 11 MATH or ELA) using Guest Account	TDS (Student)
SB-376	Slide show Item - The slide show and audio are not playing	TDS (Student)
SB-315	TDS Security Able to run any application in the background	TDS (Student)
SB-312	TDS Security Able to launch any site with use of Translation tool	TDS (Student)
SB-1052	TDS "Is This You" page does not show all settings for some tests.	TDS (Student)

#### 2015-Jan-31 (SPECIAL RELEASE)
`R01.00.19-20150131` - This release is specifically for the ItemScoring Engine with support for custom operators. Code updates are available in the ItemScoring and SharedMultiJar repositories.

#### 2015-Jan-28
`R01.00.18-20150128` - This release includes a number of bug fixes in Proctor, significant changes in TIS, multiple changes and bug fixes to test package loader stored procedures TDSDLL, and front-end enhancements to Student.
Below is the list of bug fixes since the last release:
Key	Summary	Components Affected
SB-721	Update Role Selection UI page	TDS (Proctor)
SB-357	Matrices Calculator- Not able to access the number keys on calculator	TDS (Proctor)

#### 2015-Jan-21
`R01.00.17-20150121` - This release corrects build errors that were introduced in the R01.00.15-20150116 release in TDS student and proctor code. Advanced search in the Proctor app is now working, but only lists IDs at the moment. Additionally, this release includes missing files from the Teacher Hand Scoring System (THSS) project.
Below is the list of bug fixes since last release:
Key	Summary	Components Affected
SB-500	Administration and Registration Tools Integration (fixed again)	TDS DLL
SB-285	TA interface -> Student Lookup is not working (partial fix)	TDS (Proctor)
SB-281	On the TA interface, the Advanced Search tab is not working. (partial fix)	TDS (Proctor)

#### 2015-Jan-19 (SPECIAL RELEASE)
`R01.00.16-20150119` - This release introduces the new Teacher Hand Scoring System (THSS) component. Please see the overview page for information on the available and upcoming features of THSS.

#### 2015-Jan-16 (SPECIAL RELEASE)
`R01.00.15-20150116` - This release contains fixes to a number of critical/blocker bugs in TDS/ItemRenderer for Griditem and CDATA content, ART, and TIB. Additionally, it contains a major update of the TIS component software, and new project for the Student Report Processor, which submits student XML reports to TIS. Please note that the TDS fix SB-1128 below requires updates to the content as well.
Below is the list of bug fixes since last release.
Key	Summary	Components Affected
SB-1100	ART - Add/Modify Schedule Information Unknown error	Admin and Reg Tools (ART)
SB-1093	ART - User upload file won't validate	Admin and Reg Tools (ART)
SB-1128	Student - Cannot find item, test crash	TDS (Student)
SB-730	TIB - FTP cleanup fails	Test Item Bank

#### 2015-Jan-14
`R01.00.14-20150114` - This release has bug fixes for ART and TDS. Following is the list of bug fixes since last release.
Key	Summary	Components Affected
SB-469	PROTECTED appears as another entity level in user roles	Admin and Reg Tools (ART)
SB-441	Please ensure protected roles are assignable only by users that have the role	Admin and Reg Tools (ART)
SB-145	"Other" field in Accommodation Template allows spaces, dashes and periods	Admin and Reg Tools (ART)
SB-999	Change Test XML Format to Conform to Specs	TDS (Student)
SB-814	TDS(Student): When enabling Spanish language from 'Choose Setting' page, TTS got turned off.	TDS (Student)
SB-437	TDS(Guest Student)/Feature/TTS/TTS Tracking: TTS tracking is not working for a text passage selected from two different paragraphs..	TDS (Student)
SB-433	TDS(Student_Guest)/Feature/TTS tracking: TTS tracking is not synched with TTS	TDS (Student)
SB-417	TDS(Guest Student)/Feature/TTS/TTS Tracking: TTS tracking is not working on answers.	TDS (Student)
SB-496	Create a load tester similar to the proprietary load tester	TDS Load Tester

#### 2015-Jan-07
`R01.00.13-20150107` - This release has bug fixes for ART and TDS. Following is the list of bug fixes since last release.
TDS Student change: You will not be able successfully resume a test opportunity that was paused before this set of changes is incorporated into your student server. New test opportunities will not see an impact. If you start a test opportunity after updating student and then pause the opportunity, you should not have problems resuming it. if you are using a db on your local box, delete all records from testeeresponse and testopportunity tables in session database after performing this update to student.
Key	Summary	Components Affected
SB-1089	TRUpload Institutions, Users and Students The incorrect file is upload without any validation errors.	Admin and Reg Tools (ART)
SB-1057	Partial email match treated as full match	Admin and Reg Tools (ART)
SB-860	ART Please add timing measurements to uploads ART	Admin and Reg Tools (ART)
SB-986	TRUpload Institutions, Users and Students As a state coordinator if you create a role as another state coordinator for a diffrent state and upload, it does not display and errors.	Admin and Reg Tools (ART)
SB-971	TDS Additional changes to TDS Report	TDS (Student)
SB-902	Move the tds-load-test-lib module out of TDSLoadTester repo and deprecate the entire tds-load-tester repo	TDS (Proctor), TDS (Student)
SB-887	Null Pointer Exception on createNextItemGroup(AdaptiveService.java:100)	TDS (Student)
SB-476	TDSTTS - Speak option is not available for Spanish Test	TDS (Student)
SB-278	Labels are not aligned correctly on Login page	TDS (Student)
SB-1082	TA Publish Test that can have only registration package sometimes have link to upload administration package.	Test Authoring

#### 2014 Releases
See [2014 Announcements and Releases](https://github.com/SmarterApp/Home/wiki/Announcements-and-Releases-2014)
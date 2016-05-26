### SmarterApp Announcements and Releases (2016)

#### Releases

#### 2016-May-25: R02.00.03
`R02.00.03-20160525` - This release introduces a new component named TDS Administration tool (TDS Admin), located in a new repository. The TDS Administration tool allows authorized users to manage students’ test opportunities. This software provides a web interface that allows for the selection of opportunities by SSID and/or Session ID, and apply a variety of functions to those opportunities. These functions include Extend grace period, Extend expiration date, Reopen, Restore, Reset, Invalidate, and Change segment permeability of test opportunities.

This release also includes improvements to several stored procedures that are called by TDS Admin.

Lastly, this release provides future support for importing test administration packages with new IAT (Item Authoring) features, while remaining backward compatible with legacy versions of those packages. The affected repositories in this release are:

1. [TDSDLL](https://github.com/SmarterApp/TDSDLL)
2. [TDSADMIN](https://github.com/SmarterApp/TDSAdmin) (new)

The following are the enhancements implemented since the last release:

|Key|Summary|Component Affected|
|---|---|---|
|SB-1436|TDS: Create TDS Administrative User Interface for managing assessments Task Order 17|TDS DLL, TDSAdmin|
|SB-1493|TDS client_segmentproperties are not updated correctly after spec loading|TDS (Student), TDS DLL, Test Authoring|
|SB-1494|TDSDLL: TDS is missing a seed script for session._externs table|TDS (Proctor), TDS DLL|
|SB-1498|Some files are missing required AIR License headers|TDS (Proctor), TDS DLL|
|SB-1497|Add support for new, IAT-formatted Administrative Packages for TDS and TIS|TDS DLL, Test Integration|

#### 2016-Apr-07: R02.00.02
`R02.00.02-20160407` - This release contains multiple bug fixes and enhancements.

1. [TDSDLL](https://github.com/SmarterApp/TDSDLL): Practice test is shown as completed immediately after you open the test.
2. TDS ([Student](https://github.com/SmarterApp/Student)): Student cannot log in proctor created session in case Student server and TDS mysql database run on servers with local date in different time zones.
 * Get date/time from correct sources: database for queries/comparison, local server for latency logging
 * Refactored date handling for clarity and consistency
 * There was an instance where the timing of the method would have been incorrect (fetched the date in the wrong spot in the method)

The following are the bugs fixed since the last release:

|Key|Summary|Components Affected|
|---|---|---|
|SB-1478|TDS Student: Test Completed message shows up before student even takes the test|TDS (Student), TDS DLL|
|SB-1476|TDS: Local timestamp is used where mysql database timestamp should|TDS (Student)|

#### 2016-Apr-04: R02.00.01
`R02.00.01-20160404` - This release contains multiple bug fixes and enhancements.

1. Smarter Balanced Task Order 15 includes the following security and usability changes to [ART](https://github.com/SmarterApp/ART):
  * Users are visible in ART if at least one of their roles is within the jurisdiction of the logged-in user. Furthermore, only those visible roles may be edited. Previously, users with roles outside of the logged-in user's jurisdiction would not be visible at all in ART.
  * Users can now edit their profile and reset their own passwords.
  * When a user's last role is removed, the user's account is deleted.
  * Password resets by administrators now include information about who performed the reset.
  * ART export and import formats are now harmonized, making it much easier to export, edit, and upload users in bulk.
  * Support for new Accommodations and Designated Supports file upload format (to support ISAAP tool export).
  * Updated documentation including User Guide, QA documents, Backlog, and requirements related to this task order.
2. [OpenDJ](https://github.com/SmarterApp/OpenDJ) repository: Updates to Design Doc and user provisioning script to allow optional app defined message to be included in password reset message (see above, #4).
3. [Core Standards](https://github.com/SmarterApp/CoreStandards): Mysql Datasource is configured to support idle connections check.

The following are the features implemented and bugs fixed since the last release:

|Key|Summary|Components Affected|
|---|---|---|
|SB-200|ART: error icon is hard to see for some errors|Admin and Reg Tools (ART)|
|SB-516|ART: Limit the number of student groups to which a student may belong||
|SB-850|ART: Upload Institutions, Users and Students: When a user is uploaded with invalid level field, incorrect error message is displayed|Admin and Reg Tools (ART)|
|SB-1112|ART: Permissions: Download Templates are available even when the permission has been disabled|Admin and Reg Tools (ART)|
|SB-1168|ART: System should accept explicit eligibility for school parented directly to state|Admin and Reg Tools (ART)|
|SB-1188|ART: C/M Student Groups: 'Unknown application error' displayed when associated user changes email or is deleted|Admin and Reg Tools (ART)|
|SB-1236|ART: Misleading error message in user upload validation (Access Denied)|Admin and Reg Tools (ART)|
|SB-1405|ART: Some CSV rules are not supported|Admin and Reg Tools (ART)|
|SB-1417|ART: Upload StudentGroups : Uploading of Student groups should not be provided from 2 different places|Admin and Reg Tools (ART)|
|SB-1425|ART: Export file names are different for CSV and Excel in few places|Admin and Reg Tools (ART)|
|SB-1429|ART: When modifying SSID for a student, the user is unable to save the change.|Admin and Reg Tools (ART)|
|SB-1457|ART: Create/Modify Users: Sorting functionality is not working|Admin and Reg Tools (ART)|
|SB-1468|ART: Upload institution: NCES already exists error is wrong for modifying institution|Admin and Reg Tools (ART)|
|SB-1473|ART: Upload students: Incorrect Access Denied message|Admin and Reg Tools (ART)|
|SB-1474|ART: Protected role is assignable by file upload with user without permission.|Admin and Reg Tools (ART)|
|SB-1480|ART: Wrong warning message for users with not visible roles|Admin and Reg Tools (ART)|
|SB-1481|ART: Upload student header modification, AlternateSSID to ExternalSSID|Admin and Reg Tools (ART)|
|SB-1426|ART: Improve Security and Usability Task Order 15|Admin and Reg Tools (ART)|
|SB-1426|ART: Improve Security and Usability [Task Order 15]|Admin and Reg Tools (ART), OpenDJ|
|SB-1479|CoreStandards:mysql Datasource is not configured to support idle connections check|CoreStandards|

#### 2016-Feb-29: R02.00.00
`R02.00.00-20160229` - This release features a major upgrade of Test Authoring and its components, as part of Smarter Balanced Task Orders 2 and 3: 1) [Test Authoring](https://github.com/SmarterApp/TestAuthoring), 2) [TSB](https://github.com/SmarterApp/TestSpecBank), 3) [TIB](https://github.com/SmarterApp/TestItemBank), 4) [TDSDLL](https://github.com/SmarterApp/TDSDLL), 5) [Itemselection](https://github.com/SmarterApp/ItemSelectionShell), 6) [Core Standards](https://github.com/SmarterApp/CoreStandards), 7) [ART](https://github.com/SmarterApp/ART) version updates, and 8) [Administrative](https://github.com/SmarterApp/Administrative) script updates. This additional functionality includes item bank support in TIB and Test Authoring, as well as UI enhancements and fixes to XML generation in TSB. Note that this release includes an update to the APIs that is incompatible with earlier (R01.00.xx) releases of this code (in particular, TIB APIs). The following are the features implemented and bugs fixed since the last release:

|Key|Summary|Components Affected|
|---|---|---|
|SB-1456|XML: Segment Unique ID should be different in different versions of the test|Test Authoring|
|SB-1446|Blueprints-Forms-Item pools: Name of blueprint on blueprints have different format compare to items association|Test Authoring|
|SB-1344|Change test package XML generation to match Test Authoring-produced test packages Task Order 2|Test Authoring, Test Spec Bank|
|SB-1449|Test with one operational item specified as Field Test gives different errors|TDS (Student), Test Authoring|
|SB-1458|TDS: Test is not opening with message "Unable to open a test"|TDS (Student), Test Authoring|
|SB-1315|Test package publishing should allow for absence of some associated content resources|Test Item Bank|

#### 2016-Feb-16 (SPECIAL RELEASE): R01.00.74
`R01.00.74-20160216` - In this release, unused test cases were removed from [SharedMultijar](https://github.com/SmarterApp/SharedMultijar). Additionally, this release contains TDS performance improvements with changes to the following components:

1. [TDSDLL](https://github.com/SmarterApp/TDSDLL): One update was made to StudentDLL.java for a slow query when there is a large number of existing test results.This is the query that can be skipped if there is a single form.
2. TDS ([Student](https://github.com/SmarterApp/Student)): The changes in student are primarily in a new package: tds.student.performance. Changes focus on reducing the number of calls from the application server to the database. Accomplished by replacing temporary tables with data structures, combining queries and caching.
3. TDS ([Proctor](https://github.com/SmarterApp/Proctor)): Switched the database pool from c3p0 to HikariCP, a high performance pool.

The following are the features implemented and bugs fixed since the last release:

|Key|Summary|Components Affected|
|---|---|---|
|SB-1435|Remove unused test cases from code as they are deprecated and break the build|SharedMultiJar|
|SB-622|Tutorial windows' Close button, is way up and tutorial window needs to be moved a little bit down|TDS (Student)|
|FW-PERF|TDS Performance Improvements|TDSDLL, TDS (Student, Proctor)|

#### 2015 Releases
See [2015 Announcements and Releases](Announcements-and-Releases-2015)

#### 2014 Releases
See [2014 Announcements and Releases](Announcements-and-Releases-2014)
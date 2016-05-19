SmarterApp Announcements and Releases (2014)
Releases
(Go to 2015 Releases or 2016 Releases)
2014-Dec-31
R01.00.12-20141231 - This release includes updates to source code on TDS (Student and Proctor). Test Integration System (TIS)has released to opensource community(updated on 01/02/2015).
2014-Dec-25
R01.00.11-20141225 - This release has bug fixes for ART and TDS. Following is the list of bug fixes since last release.
Key	Summary	Components Affected
SB-973	ARTCreation User As Juhi@district.comJuhi@school.com: Tester couldn't when he should or could, when he shouldn't create a user.	Admin and Reg Tools (ART)
SB-970	ART Participation Reports When one test is selected for a report, all tests are displayed and the opportunity column appears blank for some tests.	Admin and Reg Tools (ART)
SB-500	Administration and Registration Tools Integration	TDS DLL
SB-499	Role-Based Business Rules for Interim and Summative Tests	TDS DLL
SB-337	TDS(Proctor): If the proctor closes his browser by clicking on X(upper right corner), he's not prompted to enter previous session before 20 minutes mark.	TDS (Proctor)
SB-1017	TDS(student)/ EQ item: when invoking any trigonometric function by clicking on it, no parenthesis are displayed with it..please see description	TDS (Student)
SB-432	TDS(Guest Student)/Feature/TTS&TTS tracking: Grade11 Math question#6: Only part of the question is read when invoking TTS. This finding is not consistent with the other questions in the test, where questions are read in their entirety.	TDS (Student)
2014-Dec-17
R01.00.10-20141217 - This release has bug fixes for ART, TDS and TA. Following is the list of bug fixes since last release(updated on 12/18/2014).
Key	Summary	Components Affected
SB-1100	ART Add/Modify Schedule Information Unknown error	Admin and Reg Tools (ART)
SB-1095	ARTParticipation Reports is completely broken.	Admin and Reg Tools (ART)
SB-895	HTTP 504 Gateway Timeout on getTests (loadbalancer timeout is 60 seconds)	Admin and Reg Tools (ART), TDS (Student)
SB-973	ARTCreation User As Juhi@district.comJuhi@school.com: Tester couldn't when he should or could, when he shouldn't create a user.	Admin and Reg Tools (ART)
SB-986	TRUpload Institutions, Users and Students As a state coordinator if you create a role as another state coordinator for a diffrent state and upload, it does not display and errors.	Admin and Reg Tools (ART)
SB-1089	TRUpload Institutions, Users and Students The incorrect file is upload without any validation errors.	Admin and Reg Tools (ART)
SB-1023	TDS User is unable to answer any math equation question by clicking on the number keyboard provided on the screen.	TDS (Student)
SB-990	Proctored tests, student failed on loginStudent	TDS (Student)
SB-910	200 Guest Students – HTTP 504 on startTest, 500 on loginStudent, 403 on startTest, and 403 on loginStudent	TDS (Student)
SB-907	200 Guest Students - HTTP 403 on startTest – Segment initialization failed - HTTP 404 on update, Resources, loadGroup	TDS (Student)
SB-900	HTTP 504 Gateway Timeout on /student/ for 400 guest students	TDS (Student)
SB-897	TDS DEV TA Interface TA is not able to Pause the test when a student is in Review	TDS (Proctor)
SB-896	HTTP 504 Gateway Timeout on loginStudent (loadbalancer idle timeout at 60 seconds)	TDS (Student)
SB-893	HTTP 403 Forbidden on checkApproval (guest students)	TDS (Student)
SB-892	HTTP 504 Gateway Timeout on openTest (loadbalancer timeout is 120 seconds)	TDS (Student)
SB-890	java.lang.NullPointerException TestRepository.getAllTests(TestRepository.java:71)	TDS (Proctor)
SB-885	could not create Proctor: Deadlock found when trying to get lock; try restarting transaction	TDS (Proctor)
SB-816	TDS Student Interface Forbidden error message on second page of Grade 11 ELA Performance Task	TDS (Student)
SB-1082	TA Publish Test that can have only registration package sometimes have link to upload administration package.	Test Authoring
SB-1087	TA - TSB Duplicated test bug	Test Authoring, Test Spec Bank
SB-60	User is not prompted for a terminated session when working in Test Authoring.	Test Authoring
2014-Dec-10
R01.00.09-20141210 - This release has bug fixes for TDS. Following is the list of bug fixes since last release..
Key	Summary	Components Affected
SB-391	TA Interface - Paused time is not showing up.	TDS (Proctor)
SB-495	TDS (Proctor) TA without any acivity does not time out after 20 mins on IPAD device	TDS (Proctor)
SB-1035	TDS Segmentation for certain tests is not enabled in student interface even when it has been enabled in DB.	TDS (Student)
SB-1034	TDS Slow performance issue in iPad	TDS (Student)
SB-1019	TDS Content of most test items is missing spaces in between 2 or more words.	TDS (Student)
SB-1000	TDS Dev Run Diagnostics Run Diagnostics link is not functional	TDS (Student)
SB-998	TDS Dev Student Interface Header misalignment while in test	TDS (Student)
SB-799	TDS The student continues to wait for segment approval even after TA clicks on Stop Session and Log out button.	TDS (Student)
SB-777	TDS Student Interface Pagination item-TTS doesn’t stop even after moving to the next item.	TDS (Student)
SB-774	TDS Student Interface Match item- TTS is not reading the table	TDS (Student)
SB-771	TDS Student Interface Calculator- On choose settings page and inside the test the calculator selection are not matching.	TDS (Student)
SB-769	TDS Student Interface Equation items- TTS is not reading on screen keyboard	TDS (Student)
SB-322	TDS (Student) Help Guide page overlaps on "Is This Your Test?" and "Test Instructions & Help" page	TDS (Student)
2014-Dec-03
R01.00.08-20141203 - This release includes updates documentation and bug fixes for ART and TDS. Following is the list of bug fixes since last release..
Key	Summary	Components Affected
SB-515	ART Data in filter fields allow viewing of other tenant's data	Admin and Reg Tools (ART)
SB-1042	ART Add/Modify test facilities Can not delete test facility	Admin and Reg Tools (ART)
SB-1030	ART C/M Users Page takes 5 seconds to represent Associated Entity Id	Admin and Reg Tools (ART)
SB-1077	ART Create/Modify Students Not able to enter the date manually for the fields First Entry Date Into US School, Limited English Proficiency Entry Date and LEP Exit Date.	Admin and Reg Tools (ART)
SB-966	ART C/M Institutions No error message displayed for the empty required field.	Admin and Reg Tools (ART)
SB-928	Student Uploads Take Excessive Time	Admin and Reg Tools (ART)
SB-702	ART Menus don't populate immediately	Admin and Reg Tools (ART)
SB-1046	MNA View Logs Sorting and numbers for pages is missing	Monitoring And Alerting
SB-558	SB 7.0 Upgrades	TDS DLL
SB-510	API Security	TDS DLL
SB-509	Integrate with Permissions component	TDS DLL
SB-504	Monitoring and Alerting Integration	TDS DLL
SB-487	Complete testing of test package consumption	TDS DLL
SB-548	Can't start session between midnight and 1 AM	TDS (Proctor)
SB-502	Single Sign-on Integration	TDS (Proctor)
SB-508	Program Management Integration	TDS (Proctor), TDS (Student)
SB-1074	Unix timestamp passed to DLL method	TDS (Proctor), TDS (Student)
SB-1058	TDS(Student)Segmentation: Guest student cannot navigate to the next segment	TDS (Student)
SB-1008	TDS Dev Student Interface Grade 3 ELA blocker	TDS (Student)
SB-1006	TDS Dev Student Interface Questions appearing as hyperlinks	TDS (Student)
SB-1005	TDS Dev Student Interface Multiple identical audio presentations	TDS (Student)
SB-794	TDS UAT student interface Hot text - Not able to drag a text	TDS (Student)
SB-626	TDS student interface Listen to audio presentation- Does not work for lower version of FF ( 10, 15,16,17)	TDS (Student)
SB-473	TDS (Student) Few ELA Tests displays the Text vertically on clicking response box	TDS (Student)
SB-457	Enable scoring of QTI items	TDS (Student)
SB-291	TDS Student Problem Encountered message is seen while taking test	TDS (Student)
2014-Nov-20
R01.00.07-20141120 - This release has bug fixes for ART, Student and TA. Following is the list of bug fixes since last release..
Key	Summary	Components Affected
SB-1032	ART Tenancy dropdown show not all information	Admin and Reg Tools (ART)
SB-988	ART Dev Uploading Accommodations Unknown Application Error on confirmation page	Admin and Reg Tools (ART)
SB-980	ART Add/ Modify Schedule Results The Proctor is not showing up within the schedule results for the very first time slot.	Admin and Reg Tools (ART)
SB-972	ARTEntity creationAs Juhi@school.com: Institution link is enabled, and the Entity drop down contains Institution.	Admin and Reg Tools (ART)
SB-969	ART Add/Modify test facilities The Add/ Modify Test facilities section should be tenant specific but it is also displaying the test facilities for another tenant.	Admin and Reg Tools (ART)
SB-968	ART Add/Modify Schedule Results Proctor drop down and Email field in Edit Schedule Summary page is empty.	Admin and Reg Tools (ART)
SB-966	ART C/M Institutions No error message displayed for the empty required field.	Admin and Reg Tools (ART)
SB-962	ART Add/ Modify Schdule results The entry grade level dropdown within the eligible student selection page does not show any grades.	Admin and Reg Tools (ART)
SB-942	ART C/M Institutions The State Abbreviation search field in Institution tab is not populated with all state abbreviations that are present in "Add Institution Information" page.	Admin and Reg Tools (ART)
SB-936	ART Add/ Modify Schdule Information Unable to add more than one schedule rule within add schedule information.	Admin and Reg Tools (ART)
SB-927	ART Add/ Modify Test time The facility name is saved with spaces within test facilities but within add/modify test time when the same facility is selected it gives the error message that "facility name should be alphanumeric"	Admin and Reg Tools (ART)
SB-925	ART Add/Modify Schedule Information	Admin and Reg Tools (ART)
SB-922	ART Add/Modify Schdule Information When an invalid value is added within the name field at "add schedule information" page the error message is not displayed properly.	Admin and Reg Tools (ART)
SB-921	ART Add/ Modify Schedule Information The type and value fields are required fields within schedule rules section but are not displayed as required.	Admin and Reg Tools (ART)
SB-919	ART Add/ Modify Students The incorrect error message is displayed for "blank grade level when assessed" field.	Admin and Reg Tools (ART)
SB-917	ART Add/Modify Accessibility Equipment When special characters are added as value for LEP Exitdate within Equipment rules the unknown application error is displayed.	Admin and Reg Tools (ART)
SB-906	ARTAdd/ Modify Test Platforms The error message displayed for blank device name field is incorrect.	Admin and Reg Tools (ART)
SB-837	ART C/M Institutions There is discrepancy between test registration file format document and actual display for NCES Institution Id field while creating Institution.	Admin and Reg Tools (ART)
SB-835	ART C/M Institutions There is discrepancy between test registration file format document and actual display for NCESLEAID field while creating district.	Admin and Reg Tools (ART)
SB-681	ART Add/Modify Test Time Add Seat Configuration	Admin and Reg Tools (ART)
SB-651	ART Add Facility Availability/Unavailability Information -- Exception is thrown instead of appropriate error messages	Admin and Reg Tools (ART)
SB-438	ART Search	Admin and Reg Tools (ART)
SB-374	ART Add/Modify assessment information Textboxes	Admin and Reg Tools (ART)
SB-255	Discrepancies exist between the Display Name (spec doc) and column names in the UI	Admin and Reg Tools (ART)
SB-641	Wrong parameter in AIROnline.getNextItemGroup API	CAT simulator, Item Selection Shell, TDS (Student)
SB-1016	TDS Dev Student Interface Missing question when valid student is logged in	TDS (Student)
SB-1013	TDS(student): 6) Cannot submit Grade 11 ELA performance task (getting a forbidden app message)	TDS (Student)
SB-547	Student sends extra Set-Cookie headers for	TDS (Student)
SB-507	TDSDBAny error provoked on student interface is not showing up in DB	TDS (Student)
SB-812	TA Segment Pools View Item Details do not show proper search results	Test Authoring
SB-747	Test AuthoringFormsItemsGrade Search field does not return valid results	Test Authoring
SB-47	M&A doesn't log the GET api for a subject based on the tenant ID.	Test Authoring
2014-Nov-13
R01.00.06-20141113 - In this release OpenDJ repo made public and it also have some bug fixes. Following is the list of bug fixes since last release.
Key	Summary	Components Affected
SB-1003	ART Upload users Email case sensitivity	Admin and Reg Tools (ART)
SB-1002	ART Upload users Update user role information is not working correctly	Admin and Reg Tools (ART)
SB-979	ART C/M Users The user cannot select any date for February 2015 (or for February in the years before 2015).	Admin and Reg Tools (ART)
SB-965	ART State Abbreviation missing in several sections	Admin and Reg Tools (ART)
SB-840	ART Create/Modify Institutions Search functionality does not work properly if searched in a particular style	Admin and Reg Tools (ART)
SB-708	Student Schedule Report Needs Work	Admin and Reg Tools (ART)
SB-991	TDS Dev Student Interface Valid student not able to sign in	TDS (Student)
2014-Nov-06
R01.00.05-20141106 - This release has code enhancements and and bug fixes for ART, TA, PM and TSB. Following is the list of bug fixes since last release.
Key	Summary	Components Affected
SB-978	ART C/M Students Unknown Application Error	Admin and Reg Tools (ART)
SB-976	ART DEV Create/Modify User Error Messages	Admin and Reg Tools (ART)
SB-948	ART Dev Create/Modify Users Incorrect error message for invalid email address	Admin and Reg Tools (ART)
SB-926	ART Upload Students When the students are uploaded with the incorrect date format the unknown application error is displayed.	Admin and Reg Tools (ART)
SB-884	REST call to return users by role and entity fails to filter by role	Admin and Reg Tools (ART)
SB-698	Please Generate an API to Search Users	Admin and Reg Tools (ART)
SB-663	Please Provide a REST Endpoint That Returns a List of Users	Admin and Reg Tools (ART)
SB-867	ART C/M Users The institution when selected within Associated Entity Id while creating a new user displays multiple states within state dropdown for a particular Institution.	Admin and Reg Tools (ART)
SB-542	PM CCP History Expand tip	Program Management
SB-819	Test Authoring Publish Beginning a new minor version to publish shows inconsistent behavior.	Test Authoring
SB-788	Test Authoring Segment Pools Item Pool Drop down for Item Group Search field is broken	Test Authoring
SB-710	A Warning is Needed for Form Languages When There are No Items	Test Authoring
SB-941	TA Change test basic (first page) parameters bug	Test Authoring
SB-940	TA Label with name of the test and test status is not update on time	Test Authoring
SB-273	Warning messages about losing of changes	Test Authoring
SB-266	Log entries mislabeled as ERRORs	Test Spec Bank
2014-Oct-30
R01.00.04-20141030 - This release has code enhancements and and bug fixes for ART, TDS, TA, TIB and TSB. Following is the list of bug fixes since last release.
Key	Summary	Components Affected
SB-977	ART C/M Students Go to last page, "Previous" and "First" links missing in the grid.	Admin and Reg Tools (ART)
SB-967	ART C/M Institution State dropdown in school creation screen is empty for district level user	Admin and Reg Tools (ART)
SB-851	ART Participation Reports Creating Summary Report for GroupofInstitutions throws Exception	Admin and Reg Tools (ART)
SB-720	ART Create/Modify Students -- Eligible Tests are repeated for each student since different tenants are using the same test	Admin and Reg Tools (ART)
SB-829	ART Allow user to add role if the logged in user is at one level of the hierarchy that the role is assignable to.	Admin and Reg Tools (ART)
SB-734	Intermittent "disappearing tests" in Select Tests screen	Admin and Reg Tools (ART)
SB-503	ART Upload U I S "Access denied: Unknown" bug	Admin and Reg Tools (ART)
SB-707	Erroneous Filters in Schedule Report Screens	Admin and Reg Tools (ART)
SB-937	ART C/M Users The edit functionality does not work properly for c/m users	Admin and Reg Tools (ART)
SB-397	ART File upload types should be identified via the file upload form rather than by data in the first row of the file. Also support UTF-8 encoding.	Admin and Reg Tools (ART)
SB-213	C/M Students: Eligibility	Admin and Reg Tools (ART)
SB-389	All identifiers must support up to 40 characters	Admin and Reg Tools (ART)
SB-909	ART Add/Modify test facilities The test facility when created for an existing Institution gives error message.	Admin and Reg Tools (ART)
SB-512	TDS Add missing required Student Attribute fields	TDS DLL, TDS Load Tester
SB-439	TDS Missing info in XML file	TDS (Student)
SB-761	TDS(student): Tester is unable to navigate to the next question item.	TDS (Student)
SB-871	Test Authoring Subjects(Settings) Publisher Search field does not return valid results with valid state abbreviation input	Test Authoring
SB-834	Test Authoring Publish Approval History Status field is broken	Test Authoring
SB-757	TA Forms -> Forms: Language missing	Test Authoring
SB-753	Test Authoring Scoring Tools bar User is unable to view all Missing Scoring Rules for Blueprint according to the screen resolution	Test Authoring
SB-253	Item Pools: Delete functionality	Test Authoring
SB-164	Test->Scoring: Validation of tables	Test Authoring
SB-80	Search functionality for BP Reference is not working in Performance Levels	Test Authoring
SB-261	Some Grades in Test Item Bank database have null values around 12,000 items. As to my understanding an item must be associated to a particular grade.	Test Item Bank
SB-50	Adding items from TIB to Item Pool and to FormPartition does not include a search criteria based on Author, version or itemType.	Test Item Bank
SB-779	TSB Test Spec Bank Dashboard -- Exporting of "Administration" test package is failing	Test Spec Bank
SB-755	TSB Test Spec Bank Dashboard -- Role having no subscription has few errors on Test Spec Bank dashboard	Test Spec Bank
SB-844	TSB Specification Details -- Tenant Access List does not display the Added Tenant on clicking Back button	Test Spec Bank
2014-Oct-24
R01.00.03-2014-1024 - This release has code enhancements and and bug fixes for ART, TDS and other applications. Following is the list of bug fixes since last release.
Key	Summary	Components Affected
SB-933	ART C/M Users Save user	Admin and Reg Tools (ART)
SB-911	ART Create/Modify Users First name search field does not populate with First and Last name when you click on one of the options from the list.	Admin and Reg Tools (ART)
SB-905	ART Add/Modify test platforms The required fields "Browser Name" and "Browser Version" are getting saved with a blank value	Admin and Reg Tools (ART)
SB-904	ART Dev Create/Modify Student Groupd Export To Excel	Admin and Reg Tools (ART)
SB-898	Please change Delay Rule validation for assessments to allow zero	Admin and Reg Tools (ART)
SB-889	ART is giving Read timed out	Admin and Reg Tools (ART)
SB-875	ART Create/Modify Students Exported Excel file have a space (empty row) between each row	Admin and Reg Tools (ART)
SB-866	ART C/M Users The institution with the similar Institution Identifier for different states are not getting selected within Associated entity ID while adding a new user.	Admin and Reg Tools (ART)
SB-857	ART Add/Modify Schedule Information Unknown application error is thrown on "Add Schedule" without entering all required fields	Admin and Reg Tools (ART)
SB-856	ART Create/Modify Students Bind Exception error is thrown on creating new student having institution with a parent entity type as CLIENT	Admin and Reg Tools (ART)
SB-852	ART Participation Reports 'Institution' Drop down list does not populate any institutions for 'Report Type', Institution in Summary and Details tab	Admin and Reg Tools (ART)
SB-847	ART C/M Institution State abbreviation dropdown should have all states	Admin and Reg Tools (ART)
SB-843	ART Create/Modify StudentGroups Label "Responsible District Identifier" gets hidden under the text field corresponding to it	Admin and Reg Tools (ART)
SB-841	ART Upload Institutions, Users and students When the group of district is created and uploaded for group of states it gives unknown application error	Admin and Reg Tools (ART)
SB-826	ART Upload GroupofSates When incorrect/ non exisitng parent external Id is entered gives an unknown application error while uploading the file	Admin and Reg Tools (ART)
SB-817	Record count still assumes that there is a first row in the upload file	Admin and Reg Tools (ART)
SB-790	ART Upload U I S Validation messages reffering to incorrect record number	Admin and Reg Tools (ART)
SB-813	ART C/M student groups The student group search page should include the first and the last name field within search filters	Admin and Reg Tools (ART)
SB-204	Exported file (Excel or CSV) for searched records display only few records	Admin and Reg Tools (ART)
SB-129	C/M Students: District Identifier	Admin and Reg Tools (ART)
SB-115	Length specified for Email Address field in User Template not working	Admin and Reg Tools (ART)
SB-111	Field length validation for 'Delete' field in STATE/DISTRICT template not validated	Admin and Reg Tools (ART)
SB-97	C/M Students: Birth Date	Admin and Reg Tools (ART)
SB-538	PM CCP Number of pages	Program Management
SB-398	TDS(Proctor)/Login: Tester was able to login using 'password' or 'Password' for Password field	TDS (Proctor)
SB-471	TDS(Proctor)/Print Request: Print Request content is empty. Pease see detailed description and provided snapshot	TDS (Proctor)
SB-689	TDS(proctor)/Login: Tester was unable to log into proctor site with proctor5@air.org	TDS (Proctor)
SB-300	TDS(Student) Current Voice pack test is overlapping the Voice pack used	TDS (Student)
SB-360	TDS DB None of the paused test is getting expired	TDS (Student)
SB-356	Matrices Calculator :Unable to create matrix using row and column on Calculator	TDS (Student)
SB-301	In Diagnostics Screen, when clicking on 'TTS Check' button, and then after that clicking on 'No I didn't hear the voice' button, the form that is displayed has 75% of white space.'	TDS (Student)
SB-623	The time completion posted, when the student finishes the test, is wrong	TDS (Student)
SB-796	TDS Student is unable to answer the first EQ item in the second segment of the Math test	TDS (Student)
SB-809	TDS student interface Equation item- Not able to access on screen keyboard	TDS (Student)
SB-880	Test Authoring Blueprints Changing parameter values to blank, special characters, or spaces in between does not give a valid error	Test Authoring
SB-87	The file name created for downloading Complete simulation XML file to local drive doesn't reflect the name of the package. This is the same finding for all remaining packages: Registration, Administration, Scoring, and Reporting.	Test Authoring
2014-Oct-15
R01.00.02-2014-1015 - This release has updates to source code and bug fixes. Following is the list of bug fixes since last release.
SB-870 Test Authoring Subjects(Settings) User with access to the settings should be able to create any tenant for a subject.
Key	Summary
SB-870	Test Authoring Subjects(Settings) User with access to the settings should be able to create any tenant for a subject
SB-862	Search User by Email Is Broken
SB-861	"Unknown Application Error" when navigating to the last student.
SB-848	ART Create/Modify Users Unknown application error is thrown on editing/modifying Users
SB-827	ART C/M Institutions When parent entity type for a state created is edited the error message is displayed.
SB-821	State Abbreviation Filter in Users Does Not Work
SB-820	ART Validation Bugs
SB-787	ART C/M Institution Unknown application error when user creating entity
SB-783	ART C/M Students When a subject associated with the accomodation is deleted all the information related to that subject within Accommodation is not deleted from the system.
SB-780	ART Select Assessments -- Published tests that are in 'Test Spec Bank' are not displayed in 'Administration and Registration Tools'
SB-766	ART C/M Institutions State group of states parented states bugs
SB-736	Jurisdictional Behavior for Users Still Broken
SB-735	Unable to select facility in Add/Modify Schedule Results
SB-714	Mouse pointer changes to a hand (indicating a link) when the pointer hovers over a field label
SB-699	ART Extremely slow performance
SB-690	ART C/M Institutions Autofill bug
SB-605	ART Tenancy access level is broken
SB-228	Search Filters for Search Assessments should have auto populate or should not require exact search
SB-214	C/M Student group: Search
SB-150	Improve UI Behavior for Setting Numbers of Test Opportunities
SB-149	Add Test Information Page Missing Title
2014-Oct-08
R01.00.01-2014-1008 - This release includes updates to source code, as well as new and enhanced documentation.
2014-Sep-30
R01.00.00-2014-0930 - Initial release of SmarterApp source
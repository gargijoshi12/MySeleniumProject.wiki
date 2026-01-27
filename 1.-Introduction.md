* <b> Introduction</b> 
   Currently, I am working as an senior test automation engineer at EPAM Systems. I have total on 8.5 years of experience, initially two years in devolvement and 6 years in test automation. Mostly in UI automation with selenium and c#. I also have experience in API testing and Desktop testing.

* Test Automation Framework Explanation

Application is basically for drafting assistant which is used by Lawyers to draft and analyze their cases. It is available on 3 platform i.e. Web, desktop word, and Word online. 
We have a test framework designed to support all three platforms. test cases executes in all three platforms.
Basically, current project test framework is using selenium and C#. It is based on BDD approach with Page object modal. Interface dependency injection is also used.  
Interface dependency injection allows to change dependency of a page class at runtime and makes the test more flexible and easier to maintain.
Git is used for versioning control. Jenkins is used to execute test cases and report portal is used for reporting the test results.

Let me explain folder structure :
```
Common
	-Helpers Mousehelper, KeyboardHealper, PDFHelper
	-Drivers Driverfactory
	-Extensions ElementExtensions,table extensions
	-Interfaces Interface for each page , it will have page methods 
	-Constants
	-Enums
DAWeb
	-Pages , which implements interfaces from common, private element locator, page methods
	-Feaures , all the feature files. each feature file contains scenarios with test case id, priority , other tags with examples
	- StepDefinitions
		contains all step definitions 
	-Hooks
	GeneralHook file , which defines BeforeTestRun, BeforeScenario, 	AfterTestRun, AfterScenario
	-Support
	Contains dependancy file
	testsetting file , 
	reportportal config file
	
DADesktop
DAWordOnline
```
**Day to day responsibility**
1. Design and develop test scripts
2. Review and analyze requirements like what needs to be tested
3. Collaboration with developers and QA team to discuss what needs to be automated and also discuss bugs
4. Test execution and examine result
5. Maintenance of test cases in case of requirement change
6. reporting results and raising bugs
7. Meeting with team on daily standup, sprint planning, Sprint review, Demo, Retro etc.






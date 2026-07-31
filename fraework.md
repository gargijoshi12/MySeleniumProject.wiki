.claude 

--agents folder 

Test cases generator.md  
generates manages and organizes test cases in azure DevOps 

--skills folder – contains all the claude skills SKILL.md 

Create a manual test case 

Implement page object 

Submit bug 

Submit automation bug 

Test case review 

settings.json - claude code settings 

.github 

Agents folder – copilot agents 

Ado rest case generation .agent.md 

Workflows – contains all yml files 

Core reusable Engine 

Shared pipeline that actually runs playwright suite. Takes region,environment, tags as input.(reusable-playright-tests.yml) 

SCHEDULE test runs(which calls reusalble engine) 

Smoke-only.yml  

Regression after smoke.yml 

Prod-smoke.yml 

Main.yml (general purpose manual run with full region,environment,tag) inputs 

Operational data utilities 

Clear-data.yml daily cleanup that clars data 

PR gates and quality checks 

Pull-request.yml - for any pull request raised, build/type checks 

Pullrequesttitle checker.yml - checks title of PR 

Sonar-scan.yml - SonarQube static analysis on pushes/PRs to main 

Ai-labeler.yml - auto labels PR lables such as ai generrated, claude code 

src 

api 

models 

Profile.ts 

Dealproofcontact.ts 

Services (call multiple clients) 

Such as dealproofservice.ts 

DeleteprofilebyID() getprofilebyid and deleteprofile 

Sharedealproofprofie ==>getcontacts from accountclient, shareprofile 

Clients 

Profile-client.ts 
createprofile(), deleteprofile(), getProfilebyID() 

Basetrdraftingclient.ts 

Base class which has common params like baseurl, build custom header , get token from session storage,  

 

Api auth token is not hardcoded or set manually anywhere. It is read at test runtime from the browsers storage. 

(window.sessionStorage.getITem(‘OrchestrationToken’) 

Fixture 

constants  

export const DEFAULT_WORDNAME=”ABC.docx” 

export const BG_COLOUR=’rgb(29,75,34)’ 

Credentials 

Credentialmanager.ts key value pair 

Enums 

Such as agreementType 

Skills 

Regions 

Practicetype 

Fixtures 

A11yFixture.ts 

There are several type.d.ts files like for TestType is declared under type.d.ts file export type TestType = ‘web’| ‘wordOnline’ | ‘Desktop’  

export type FileType = { fileNAme:string; filePAth:string;} 

.d.ts file contains onlt type information, no executable code. If file has a fucntion, variable assignment, class with logic use .ts file 

Commonfixture.ts 

--common fxture for all feature fixture 

DealproofFixture.ts 

Locale 

Different locale folders like en-au,en-ca,en-gb,en-us, which will contain locale  specific data class files  

I18n.ts- which will ininitialize i18next  

Testdata 

Some tests use json files , such as  updatenew agreement 

Some tests use array of test data 

Envdetails.json 

sharedcontext 

 

Pages 

All the pages, componants ,custom elements such as checkbox, accordian element 

Tests 

Have createprofile.spec.ts 

All validations 

Utilitites 

All generix helper like collectionhelper 

Date utils 

 

test-results 

.env 

.gitignore 

Eslint.config.mjs 

Playwright.config.ts 

Give path to globalsetup/teardown files 

Testdirectory 

Snapshotdirectory 

FullyPArallel: true 

Retires:1 

Retrystretegy:isolated 

Workers 

Grep: filter tests by region from .env file 

Readme.md 

RpConfig.js 

Sonar-project.properties 

 

 

 

 

 

 
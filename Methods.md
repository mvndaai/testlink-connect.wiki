The hopefully in the future we will support all the methods that the [java implementation](http://testlinkjavaapi.sourceforge.net/apidocs/br/eti/kinoshita/testlinkjavaapi/TestLinkAPI.html) supports.

### createTestCase
**required parameters:**
[testprojectid](./Parameters#testprojectid)
[testsuiteid](./Parameters#testsuiteid)
[testcasename](./Parameters#testcasename)
[authorlogin](./Parameters#authorlogin)
[summary](./Parameters#summary)
[steps](./Parameters#steps)

    var obj = {
        testprojectid:"54321",
        testsuiteid:"12234",
        testcasename:"Name of test case",
        authorlogin:"username",
        summary:"A summary"
    };
    tc.createTestCase(obj,function(callback){ console.log(callback); });


### getBuildsForTestPlan
**required parameters:**
[testplanid](./Parameters#testplanid)

    var obj = {testplanid: "111111"};
    tc.getBuildsForTestPlan(obj,function(callback){ console.log(callback); });

### getDevKey

    console.log (tc.getDevKey());


### getExecCountersByBuild
### getFirstLevelTestSuitesForTestProject
### getFullPath
**required parameters:**
[nodeid](./Parameters#nodeid)

    var obj = {nodeid:"555555"};
    tc.getFullPath(obj,function(callback){ console.log(callback); });

### getLastExecutionResult
**required parameters:**
[testplanid](./Parameters#testplanid)

**interchangeable parameters:**
[testcaseexternalid](./Parameters#testcaseexternalid)
[testcaseid](./Parameters#testcaseid)


    var objExternal = {testplanid:"111111", testcaseexternalid:"TC-444444" };
    tc.getLastExecutionResult(objExternal,function(callback){ console.log(callback); });

    var objInternal = {testplanid:"111111", testcaseid:"222222" }
    tc.getLastExecutionResult(,function(callback){ console.log(callback); });


### getProjectPlatforms
### getProjects
### getProjectTestPlans
### getTestCase
### getTestCaseAttachments
### getTestCaseCustomFieldDesignValue
### getTestCaseIDByName
### getTestCasesForTestPlan
### getTestCasesForTestSuite
### getTestLinkVersion
### getTestPlanByName
### getTestPlanPlatforms
### getTestProjectByName
### getTestSuitesForTestPlan
### getTestSuitesForTestSuite
### getUrl

    console.log (tc.getUrl());

### getUserByID
### getUserByLogin
### removePlatformFromTestPlan
### reportTCResult
### reportTCResultOverwrite
### setTestCaseExecutionType
### updateTestCase
### updateTestCaseCustomFieldDesignValue
### uploadTestCaseAttachment






The hopefully in the future we will support all the methods that the [java implementation](http://testlinkjavaapi.sourceforge.net/apidocs/br/eti/kinoshita/testlinkjavaapi/TestLinkAPI.html) supports.

### createTestCase
**parameters:**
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
**parameters:**
[testplanid](./Parameters#testplanid)

    var obj = {testplanid: "111111"};
    tc.getBuildsForTestPlan(obj,function(callback){ console.log(callback); });

### getDevKey

    console.log (tc.getDevKey());


### getExecCountersByBuild
### getFirstLevelTestSuitesForTestProject
### getFullPath
### getLastExecutionResult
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
### getUserByID
### getUserByLogin
### removePlatformFromTestPlan
### reportTCResult
### reportTCResultOverwrite
### setTestCaseExecutionType
### updateTestCase
### updateTestCaseCustomFieldDesignValue
### uploadTestCaseAttachment






# Codebeamer xUnit Uploader Plugin

_Source HTML: 3291465.html_

Codebeamer xUnit Uploader Plugin

[TABLE]

This plugin publishes xUnit Results into Codebeamer test cases and test runs.

It collects the unit test xml result files generated during build and processes them as follows:

Takes the root node and processes each \<testcase\> subnodes as follows:

â€¢ Builds ( if does not exist ) a test case folder structure based on the value of "classname" property

â€¢ Creates ( if if does not exist ) a testcase based on its "name" property

â€¢ Creates a testrun record and sets the testresult to Failure state if the testcases have any child element from the following set:

â—¦ \<failure\> , \<error\>, \<skipped\>, \<rerunFailure\>

â—¦ Otherwise the test run result will be set to Passed.

A sample output xml can be defined as follows:

``` Preformatted
<?xml version="1.0" encoding="UTF-8"?>

<testsuite>

<testcase name="testcase0-success" classname="com.intland.testcases" time="2.382">

</testcase>

<testcase name="testcase1-fail" classname="com.intland.testcases" time="2.382">

 <failure/>

</testcase>

<testcase name="testcase2-error" classname="com.intland.testcases" time="2.382">

 <error/>

</testcase>

<testcase name="testcase3-skipped" classname="com.intland.testcases" time="2.382">

 <skipped/>

</testcase>

<testcase name="testcase4-rerun-fail" classname="com.intland.testcases" time="2.382">

 <rerunFailure/>

</testcase>

<testcase name="testcase5-other" classname="com.intland.testcases" time="2.382">

 <other/>

</testcase>

</testsuite>
```

Install Plugin

Go to "Manage jenkins" page and click on "Plugin manager".

![](../../codebeamer/images/3291465_xunit3.png)

You have two options to install:

â€¢ First case:

a. Go to the Available tab.

b. Select XUnit Uploader plugin.

c. Click on "Install without restart" button.

â€¢ Second case:

a. Download the plugin source code from [GitHub](https://github.com/jenkinsci/codebeamer-xunit-uploader-plugin)![](../../codebeamer/images/out_336.png) and build it.

b. Go to Advanced tab.

c. Go to Upload Plugin section and upload the hpi file.

Add Plugin

1. Go to the settings page of your jenkins job. ![](../../codebeamer/images/3291465_xunit4.png)

2. Go to "Post-build Actions" tab and click on "Add post-build action" button. ![](../../codebeamer/images/3291465_xunit2.png)

3. Select Codebeamer XUunit Uploader plugin. ![](../../codebeamer/images/3291465_xunit1.png)

Plugin Settings

Now you can see the following screen:

![](../../codebeamer/images/3291465_xunit5.png)

Options:

â€¢ Disable XUnit Uploader

If this is set to true then the plugin does not upload test results to Codebeamer.

â€¢ Codebeamer URL

You can set the URL of Codebeamer instance. It is mandatory.

â€¢ Credentials

You can set a Codebeamer user, user should have "Rest / Remote API - Access" permission. It is mandatory.

â€¢ Test Configuration ID

You can set a test configuration to the generated test cases. It is mandatory.

â€¢ Test Case Tracker ID

You can set a test case tracker. The generated test cases are created on this tracker. It is mandatory if test case id is not set.

â€¢ Test Case ID

You can set a parent test case item. The generated test cases are created under this item. It is optional. Warning: This option override test case tracker option!

â€¢ Test Run Tracker ID

You can set a test run tracker. The generated test case runs are created on this tracker. It is mandatory.

â€¢ Release ID

You can set a release. This is set in all generated test case run items. It is optional

â€¢ Test Results Directory

You can set the test result directory. This contains the test result xml files. You can use relative path and the root folder is the workspace folder of your jenkins job in this case. It is mandatory.

â€¢ Default Package Prefix

You can set a package prefix. It is optional. For example: abc.test.ng In this case the test results are filtered by this prefix.

Was this helpful?

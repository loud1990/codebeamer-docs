# Codebeamer xUnit-jMeter Results Trend Publisher Plugin

_Source HTML: 1305182.html_

Codebeamer xUnit-jMeter Results Trend Publisher Plugin

[TABLE]

â€¢ This plugin publishes xUnit/jMeter Results Trend historical information on specified Codebeamer Wiki Pages.

â€¢ The plugin is available through the [jenkins plugin manager](https://wiki.jenkins-ci.org/display/JENKINS/Codebeamer+Result+Trend+Updater+Plugin)![](../../codebeamer/images/out_336.png).

â€¢ for xUnit test results - JenkinsBuildTrends.

![](../../codebeamer/images/1305182_JenkinsJunitTests_03.png)

â€¢ For performance results ([Performance plugin](https://wiki.jenkins-ci.org/display/JENKINS/Performance+Plugin)![](../../codebeamer/images/out_336.png)) JenkinsPerformanceTrends.

![](../../codebeamer/images/1305182_JenkinsPerformance_03.png)

Configuration

This plugin is a post build plugin meaning that it can be used in the "Post-build Actions" section.

The plugin needs three parameters to function:

â€¢ Wiki page URI: URI of an existing wiki page in a local or hosted Codebeamer instance (example: https://Codebeamer.com/cb/wiki/xxxxx), if the page is empty the plugin will also insert the appropriate chart wiki plugin.

â€¢ username: username of the account with sufficient privileges to update the wiki page.

â€¢ password: password of the account with sufficient privileges to update the wiki page.

![](../../codebeamer/images/1305182_configuration.png)

Was this helpful?

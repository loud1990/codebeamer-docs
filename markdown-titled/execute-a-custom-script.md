# Execute a custom script

_Source HTML: 649989.html_

Execute a custom script

Script action is a workflow action which executes a script on workflow transition.

Important: Security of the Workflow Transition scripts

The Workflow Transition scripts is a powerful tool, and as such "great power comes great responsibility": the System Administrators must carefully review the transition scripts: so they don't cause any malfunctions, malicious attacks or security problems in your Codebeamer System !

To enforce the security reviews the execution and location of the Workflow Scripts has been revised in Codebeamer 9.4. This means that:

[TABLE]

Script execution

In Codebeamer 20.07 and older:

â€¢ Custom scripts are always executed in a separate thread with a default execution timeout.

â€¢ The script execution timeout can be configured via System Admin â†’ Application Configuration, e.g.:

``` Preformatted_1

{

   "workflowAction" : {

      "scriptTimeoutInSeconds" : 2

   }

}
```

â€¢ Scripts, that do not finish their execution within the configured timeout, will be cancelled, but the overall transaction will commence.

In Codebeamer 20.11 and newer:

â€¢ Custom scripts by default are executed in the current thread/transaction without any execution timeout.

â€¢ In order to run scripts in an extra thread/transaction, you need to explicitly configure scriptTimeoutInSeconds to be greater than 0.

Handling errors when a legacy Script is rejected

When a legacy Script in a Workflow Transition is rejected because of the security settings that may cause that the users cannot execute certain Workflow transition on items. This will appear like an error message:

![](../../codebeamer/images/649989_legacyScriptRejected.png)

To fix this problem a System Administrator do this:

â€¢ Carefully review the source-code of the Workflow script that was used in the Tracker

â€¢ Once the script is Approved, must upload the script source to a new file in config/scripts/workflow folder

â€¢ Reconfigure the Tracker to use this new Script file. For example using the "sample.groovy" needs this configuration: ![](../../codebeamer/images/649989_vetoOnException.png)

After this is fixed the Workflow transition will work again.

It is important to note that if the "Veto on Exception" flag is set to "false" that means when the missing or insecure Script is NOT executed that will NOT prevent/Veto the transition, but the user will receive just a warning message about the missing or insecure Script. This situation can be same way corrected as described above.

Using scripts

First a System Administrator must carefully review and approve the Workflow transition script and then upload the script file to the "config/scripts/workflow" directory below your Codebeamer installation.

After this the uploaded can be used in the Tracker-configuration like:

![](../../codebeamer/images/649989_usingScriptAsWorkflowAction.png)

The action has three parameters:

â€¢ Script Type is the script type/language.

â€¢ Script Path is the file name of the script to execute.

â€¢ Veto on exception whether a script execution error should abort the triggering event (true), or simply be logged (false).

Currently the following script languages are supported:

â€¢ [Groovy](http://groovy-lang.org/documentation.html)

â€¢ [Java Script](https://www.oracle.com/technical-resources/articles/java/jf14-nashorn.html) (Server-side)

Writing the Workflow action as a script can have advantages.

â€¢ Deployment is easier: no need to compile, deploy and restart the Codebeamer server for development.

â€¢ Code is more compact: by using advanced features of Groovy your code can be shorter.

â€¢ Quick to adapt: if the requirement changes it is easier to adjust by simply changing the Groovy script.

Has the following disadvantages:

â€¢ Scripts are a potential security risk.

â€¢ No compile time errors/warnings. Errors can only be detected at run time.

Script execution context

Within a script, you have access to these context objects/variables:

[TABLE]

Please note: For each triggering event, the script is called twice.

â€¢ Once before the triggering event is processed on the subject item.

â€¢ Once after the triggering event was processed successfully on the subject item.

You can differentiate between the two executions by checking the value of the variable beforeEvent. Throwing com.intland.codebeamer.event.util.VetoException by scripts is only allowed during the before phase and will be ignored in the after phase.

Example script

An (outdated) example for a custom script can be found [here](../../codebeamer/developers_guide/650335.html#wwID0EML6FB "An example scripted Workflow transition: How to configure Codebeamer to synchronize Leads tracker with others using a custom Workflow action").

Was this helpful?

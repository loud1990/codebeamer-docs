# Debugging Codebeamer customizations

_Source HTML: 794800.html_

Debugging Codebeamer customizations

Customizations running in Codebeamer can be debugged by starting Codebeamer with debugging enabled and connecting a debugger to the running Codebeamer instance.

It is highly recommended that you use a local Codebeamer installation to debug your customizations and not run the companies test or even the production server in debug-mode.

[TABLE]

Starting Codebeamer in Debug-Mode

Assuming your Codebeamer is started automatically as a service, make sure that service is stopped.

After doing that open a console, cd to CODE_BEAMER/tomcat/bin and execute catalina.bat jpda run (Windows) or ./catalina.sh jpda run (Linux)

Once you did that you should see Codebeamer / Tomcat starting in the console listening for a debugger to connect on port 8000.

![](../../codebeamer/images/794800_1567503926675.png)

Once startup is complete you will be able to connect to Codebeamer using the usual URL.

![](../../codebeamer/images/794800_1567503963604.png)

Setup Remote Debugging in Eclipse

â€¢ Select Run / Debug Configurations menu item.

![](../../codebeamer/images/794800_pasted-753b65b1b98092766d6d6e6ef32f9907.png)

â€¢ On the appearing window Select Java Remote Application.

![](../../codebeamer/images/794800_pasted-fdc7f82c5c2c0684cf8dc98a8ff71b5c.png)

â€¢ Press Right mouse click on this menu item and Select New.

â€¢ Specify a name for the new Debug Configuration.

â€¢ Default connection type and property should be fine if you are debugging a local Codebeamer instance.

![](../../codebeamer/images/794800_pasted-daca18ad41cc9a57b207a44b153d4957.png)

â€¢ Click on the Debug button.

â—¦ Check the debug tab (if does not exists you can add using the Windows / Show View menu item)

â—¦ If something went wrong error occurs.

â€¢ Set a breakpoint in the code and start using your server.

â—¦ Open your local Codebeamer.

â—¦ Run will stop for debugging on your breakpoint.

![](../../codebeamer/images/794800_pasted-16e2c41f83a0d79dc1a89d700cff9c18.png)

![](../../codebeamer/images/794800_pasted-b0d152a21e4e18925396a7ed0bc0ded7.png)

Remote Debugging in Other IDEs

Please refer to the documentation of your favorite IDE to find out how to setup remote debugging.

When configuring the remote debugger make sure to use settings:

â€¢ Transport: Socket.

â€¢ Debugger Mode: Attach.

â€¢ Host: localhost or the IP host name of the machine running Codebeamer in debug-mode.

â€¢ Port: 8000.

[TABLE]

Was this helpful?

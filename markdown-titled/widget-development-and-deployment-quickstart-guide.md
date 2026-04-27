# Widget Development and Deployment Quickstart Guide

_Source HTML: 2022620.html_

Widget Development and Deployment Quickstart Guide

How to write and deploy a custom Widget

[TABLE]

Prerequisites

Before starting, make sure that the followings are installed:

â€¢ At least Java JDK 1.8 (Oracle or OpenJDK).

â€¢ Eclipse IDE, this guide uses Eclipse Luna. Check whether the Eclipse installation has [Eclipse Maven Integration](https://projects.eclipse.org/projects/technology.m2e).

â€¢ Download the example project from [here](https://codebeamer.com/cb/displayDocument/demo-widget.zip?doc_id=64914393). Extract the .zip file to a folder.

â€¢ Copy the cb.jar file from CODEBEAMER_HOME/tomcat/webapps/cb/WEB-INF/lib/cb.jar to a folder.

Set up the Development Environment

Step 1. Import the project

Open Eclipse and choose the File \> Import menu option:

![](../../codebeamer/images/2022620_Step_1_import_the_project.png)

Select Existing Maven Projects, and select the extracted project:

![](../../codebeamer/images/2022620_Choose_Existing_Maven_Projects.png)

![](../../codebeamer/images/2022620_Choose_Existing_Maven_Projects2.png)

When the import is successful, then the project appears on the left side:

![](../../codebeamer/images/2022620_project_appears_on_the_left_side.png)

Step 2. Rewrite the path of cb.jar

The Maven build process will download all the dependencies, but the path to cb.jar have to be set manually. Its standard location is CODEBEAMER_HOME/tomcat/webapps/cb/WEB-INF/lib/cb.jar.

![](../../codebeamer/images/2022620_Step_2._Rewrite_the_path.png)

Build the code

This example project contains a simple Widget, which has a single field:

![](../../codebeamer/images/2022620_Build_the_code.png)

And renders this field as text:

![](../../codebeamer/images/2022620_renders_this_field_as_text.png)

Right click on the pom.xml file, and Select Run As \> Maven build.

![](../../codebeamer/images/2022620_mceclip115aa8f425c6.png)

Type "clean install" into the Goals field and click Run.

![](../../codebeamer/images/2022620_clean_install.png)

The console tab should display something like this:

![](../../codebeamer/images/2022620_console_tab.png)

The target directory contains the compiled jar file:

![](../../codebeamer/images/2022620_target_directory.png)

Deploy the Widget

Step 1. Stop the running Codebeamer instance

See [Starting/Stopping Codebeamer](../../codebeamer/install_guide/8689.html#wwID0EFF2HB "Installing Codebeamer").

Step 2. Copy the Widget jar file

Copy the jar file created by the Maven build process (demo-widget-0.0.1.jar) to CODEBEAMER_HOME/tomcat/webapps/cb/WEB-INF/lib.

![](../../codebeamer/images/2022620_Step_2._Copy_the_Widget_jar_file.png)

Step 3. Start the Codebeamer instance

See [Starting/Stopping Codebeamer](../../codebeamer/install_guide/8689.html#wwID0EFF2HB "Installing Codebeamer").

Step 4. Verify that the Widget is deployed

When properly deployed, the Widget shows up in the proper category on Widget Browser:

![](../../codebeamer/images/2022620_Step_4._Verify_that_the_Widget_is_deployed.png)

Troubleshooting & Important Notes

i18n of labels

Every widget needs a couple of labels to render properly which need to be specified in the my-ApplicationResources.properties file inside the src/main/resources folder. See [Widget Development Documentation](../../codebeamer/user_guide/1469179.html#wwID0EKC6Q "Widget Development Documentation") for more details.

Our recommended format for name and description:

â€¢ dashboard.X.widget.name - Widget's name label on Widget Browser.

â€¢ dashboard.X.widget.short.description - Widget's description on Widget Browser.

Mandatory format for attribute labels:

â€¢ widget.editor.field.label.X

If the my-ApplicationResources.properties file is already in use for other purposes, merge the widget-related labels into that file! (Its expected location is CODEBEAMER_HOME/tomcat/webapps/cb/WEB-INF/lclasses)

Widget not recognized

Codebeamer application uses Spring annotations to discover Widgets. If the widget does not show up in the Widget Browser, then double check these:

â€¢ Widget class and constructor of Widget class have the Jackson annotations like in the demo project.

â€¢ WidgetInformation class has @Component annotation.

â€¢ Renderer classes have @Component annotation and a unique @Qualifier.

â€¢ Constructor of Renderer classes have @Autowired annotation.

â€¢ WidgetFactory class has @Component annotation and a unique @Qualifier.

â€¢ Constructor of Renderer classes have @Autowired annotation. Renderer parameters reference the correct @Qualifiers.

â€¢ getInjectableValues method in WidgetFactory class use the same identifiers as @JacksonInject annotations on the Widget constructor.

Widget not available

[TABLE]

If a Dashboard contains a Widget, which is not present in the system, then Codebeamer shows the following error:

![](../../codebeamer/images/2022620_widgetnotavailable.png)

Double check that the correct jar file is in CODEBEAMER_HOME/tomcat/webapps/cb/WEB-INF/lib.

Was this helpful?

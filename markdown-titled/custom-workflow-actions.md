# Custom Workflow Actions

_Source HTML: 825237.html_

Custom Workflow Actions

Developing own/custom [Workflow Actions](../../codebeamer/user_guide/816604.html#wwID0ETM1Y "Workflow Actions") in [Java](https://en.wikipedia.org/wiki/Java_%28programming_language%29) requires a Java 7 or newer Standard Edition (SE) [Java Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (JDK) plus the following frameworks/libraries:

[TABLE]

You also need cb.jar from the directory ~/CB-../tomcat/webapps/cb/WEB-INF/lib of the Codebeamer 7.8.0 or newer installation, you want to develop new custom workflow actions for. [Workflow Actions](../../codebeamer/user_guide/816604.html#wwID0ETM1Y "Workflow Actions") are [methods](https://en.wikipedia.org/wiki/Method_%28computer_programming%29) of Java [classes](https://en.wikipedia.org/wiki/Class_%28computer_programming%29). For example: [Create a new baseline](../../codebeamer/user_guide/816624.html#wwID0E4ZBZ "Create a New Baseline"):

``` Preformatted



package com.intland.codebeamer.example.actions;



import javax.servlet.http.HttpServletRequest;



import org.springframework.beans.factory.annotation.Autowired;

import org.springframework.stereotype.Component;



import com.intland.codebeamer.controller.ArtifactController;

import com.intland.codebeamer.manager.workflow.ActionCall;

import com.intland.codebeamer.manager.workflow.ActionParam;

import com.intland.codebeamer.manager.workflow.WorkflowAction;

import com.intland.codebeamer.manager.workflow.ActionParam.Type;

import com.intland.codebeamer.manager.workflow.WorkflowPhase;

import com.intland.codebeamer.persistence.dto.ArtifactDto;

import com.intland.codebeamer.persistence.dto.TrackerDto;

import com.intland.codebeamer.persistence.dto.UserDto;



@Component("baselineCreator")

@WorkflowAction(value="baselineCreator", iconUrl="/images/Snapshot.png", helpUrl="https://codebeamer.com/cb/wiki/816624")

public class BaselineCreator {

   @Autowired

   private ArtifactController artifactController;



   @ActionCall(WorkflowPhase.After)

   public ArtifactDto createBaseline(HttpServletRequest request, UserDto user, TrackerDto tracker,

                                     @ActionParam(value="baselineScope", options={"project", "tracker"}, required=true) String scope,

                                     @ActionParam(value="baselineName",  required=true, width=60)                       String name,

                                     @ActionParam(value="baselineDescription", type=Type.wikitext, width=60, height=2)  String description

                                     ) throws Exception {

      ArtifactDto baseline = ...



      artifactController.createArtifact(request, user, tracker.getProject(), baseline, null);



      return baseline;

   }

}
```

We recommend, that the [package](https://en.wikipedia.org/wiki/Java_package)![](../../codebeamer/images/out_336.png) of your custom actions should be a sub-package of com.intland.codebeamer, e.g.

``` Preformatted

com.intland.codebeamer.<mycompany>.actions
```

You can use any package name, but when using a sub-package of com.intland.codebeamer, your new actions can be automatically detected and deployed by the [Component](http://docs.spring.io/spring-framework/docs/3.2.15.RELEASE/javadoc-api/org/springframework/stereotype/Component.html)![](../../codebeamer/images/out_336.png) scan during Codebeamer startup:

``` Preformatted



package com.intland.codebeamer.example.actions;



import org.springframework.stereotype.Component;



@Component("baselineCreator")

public class BaselineCreator {

   ...

}
```

The component id/name (if any) should be the same than the @WorkflowAction id/name (see below).

If your custom workflow action is not a [Component](http://docs.spring.io/spring-framework/docs/3.2.15.RELEASE/javadoc-api/org/springframework/stereotype/Component.html)![](../../codebeamer/images/out_336.png) in a sub-package of com.intland.codebeamer, then you must provide extra [\<bean\> configuration](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/beans.html)![](../../codebeamer/images/out_336.png) for your custom workflow action in:

``` Preformatted

~/CB-../tomcat/webapps/cb/WEB-INF/classes/my-ApplicationContext.xml
```

Classes providing workflow actions must be annotated as @WorkflowAction.

``` Preformatted



import com.intland.codebeamer.manager.workflow.WorkflowAction;



@WorkflowAction(value="baselineCreator", iconUrl="/images/Snapshot.png", helpUrl="https://codebeamer.com/cb/wiki/816624")

public class BaselineCreator {

  ...

}
```

There is no special [interface](https://en.wikipedia.org/wiki/Interface_%28Java%29)![](../../codebeamer/images/out_336.png) to implement or [base class](https://en.wikipedia.org/wiki/Inheritance_%28object-oriented_programming%29)![](../../codebeamer/images/out_336.png) to extend.

The @WorkflowAction[annotation](https://en.wikipedia.org/wiki/Java_annotation)![](../../codebeamer/images/out_336.png) has the following attributes:

â€¢ valuethe id/name of the workflow action. This value must not be changed over the lifetime of an action, otherwise configured action invocations will not longer work!

â€¢ iconUrlthe relative path to the icon/image of this workflow action (optional). The icon/image must reside in (a subfolder of) ~/CB-../tomcat/webapps/cb.

â€¢ helpUrlthe URL of the online help (wiki) page for this workflow action (optional). The URL can be absolute or relative.

If an action implementation needs access to other Codebeamer [APIs](https://en.wikipedia.org/wiki/Application_programming_interface)![](../../codebeamer/images/out_336.png), the action class should simply declare appropriate [@Autowired](http://docs.spring.io/spring-framework/docs/3.2.15.RELEASE/javadoc-api/org/springframework/beans/factory/annotation/Autowired.html)![](../../codebeamer/images/out_336.png) variables:

``` Preformatted



import org.springframework.beans.factory.annotation.Autowired;

import com.intland.codebeamer.controller.ArtifactController;



public class BaselineCreator {

   @Autowired

   private ArtifactController artifactController;



   ...

}
```

Each class annotated as @WorkflowAction, must have (at least) one [method](https://en.wikipedia.org/wiki/Method_%28computer_programming%29)![](../../codebeamer/images/out_336.png) annotated with @ActionCall:

``` Preformatted



import com.intland.codebeamer.manager.workflow.ActionCall;

import com.intland.codebeamer.manager.workflow.WorkflowAction;

import com.intland.codebeamer.manager.workflow.WorkflowPhase;



@WorkflowAction(value="baselineCreator", iconUrl="/images/Snapshot.png", helpUrl="https://codebeamer.com/cb/wiki/816624")

public class BaselineCreator {

   ...



   @ActionCall(WorkflowPhase.After)

   public ArtifactDto createBaseline(...) {

      ...

   }

}
```

Action methods can have any name and return type and should be public.

The @ActionCall [annotation](https://en.wikipedia.org/wiki/Java_annotation)![](../../codebeamer/images/out_336.png) has only one parameter, that defines the phase of event processing, where the method should be called:

â€¢ BeforeCall the method before the triggering event is actually executed on the subject item.In this phase of event processing, the method can make modifications to the subject item and also reject/deny executing the event by throwing a VetoException.

â€¢ AfterCall the method after the triggering event was successfully executed on the subject item.In this phase of event processing, modifications to the subject item are not allowed/persisted any more but the method can still abort the event processing by throwing an exception.

Methods annotated as @ActionCall must be

â€¢ [Deterministic](https://en.wikipedia.org/wiki/Deterministic_algorithm)![](../../codebeamer/images/out_336.png)

â€¢ [Stateless](https://en.wikipedia.org/wiki/Stateless_protocol)![](../../codebeamer/images/out_336.png)

â€¢ [Thread-safe](https://en.wikipedia.org/wiki/Thread_safety)![](../../codebeamer/images/out_336.png)

Context specific information required by the method, must be declared as [parameters](https://en.wikipedia.org/wiki/Parameter_%28computer_programming%29)![](../../codebeamer/images/out_336.png). The following context information is available:

â€¢ BaseEvent\<ArtifactDto,TrackerItemDto,ActionData\>, to receive the triggering event, where

â—¦ getUser() is the user, that initiated the event/action.

â—¦ getRequest() is the request, that triggered the event/action (can be null for automatically triggered events, e.g. escalation).

â—¦ getSource()is the action source/context, e.g.:

â–ª a WorkflowTransitionDto

â–ª a TrackerItemEscalationRuleDto

â–ª a TrackerViewDto

â—¦ getSecondarySource() is the tracker item, that is subject of the triggering event.

â—¦ getData() is additional information about the action source/context/environment.

â€¢ UserDto, to receive the user, that executes the action (this is not necessarily the same than the request initiator).

â€¢ HttpServletRequest, to receive the request, that triggered the event/action. Can be null, for automatically triggered events, e.g. escalation.

â€¢ ActionData, to receive additional information about the action source/context/environment.

â€¢ ArtifactDto, to receive the action source/context, e.g.

â—¦ a WorkflowTransitionDto

â—¦ a TrackerItemEscalationRuleDto

â—¦ a TrackerViewDto

â€¢ ProjectDto, to receive the context project of the event/action

â€¢ TrackerDto, to receive the context tracker of the event/action

â€¢ WorkflowActionDto, to receive the current action to execute (including parameters) (read-only)

â€¢ TrackerItemDto, to receive the current tracker item to process

You can also declare a parameter with a specific source/context type, e.g. WorkflowTransitionDto. The value of such parameters will be null, if the actual source/context is not an object of this type. Action specific parameters must be annotated as @ActionParam and can have the following supported types:

â€¢ String for (Wiki)Text, Country, Language and Color parameters

â€¢ int or Integer for integer numbers

â€¢ double or Double for floating point numbers

â€¢ long or Long for durations (in ms)

â€¢ Date for date/time

â€¢ boolean or Boolean for true or false

â€¢ UserDto for a user

â€¢ ArtifactDto for a user group

â€¢ RoleDto for a role

â€¢ NamedDto for a project member, which can be a

â—¦ UserDto for a user

â—¦ RoleDto for a role

â—¦ ArtifactDto for a user group

â—¦ TrackerLayoutLabelDto for a member field

â€¢ ProjectDto for a project

â€¢ TrackerDto for a tracker

â€¢ TrackerLayoutLabelDto for a tracker field

â€¢ TrackerChoiceOptionDto for a choice option

â€¢ TrackerItemDto for a tracker item

â€¢ AssociationDto for an association

Parameters with simple types (int, double, long and boolean) are implicitly required. For other parameters the value can be null, unless you declare it explicitly as required=true. If a parameter can have multiple values, you must declare it of the appropriate type as follows:

â€¢ Collection,

â€¢ List or

â€¢ Set

The @ActionParam[annotation](https://en.wikipedia.org/wiki/Java_annotation)![](../../codebeamer/images/out_336.png) supports the following attributes:

â€¢ value is the parameter name (required). This value must not be changed over the lifetime of an action, otherwise actual parameter values of configured action invocations won't be longer assigned to this parameter!

â€¢ type is the parameter type. It is typically implicit, but needs to be specified explicitly for ambiguous types, e.g. String can be Text, but also Country, Language, Color and even Choice.

â—¦ implicit

â—¦ text

â—¦ wikitext

â—¦ integer

â—¦ decimal

â—¦ bool

â—¦ date

â—¦ duration

â—¦ country

â—¦ language

â—¦ choice

â—¦ user

â—¦ group

â—¦ role

â—¦ member

â—¦ project

â—¦ tracker

â—¦ field

â—¦ item

â—¦ reference

â—¦ association

â€¢ required, whether a parameter value is required (true) or optional (false). Default is required=false.

â€¢ options, are the possible choice option names for a choice parameter. E.g.

``` Preformatted_1



@ActionParam(value="baselineScope", options={"project", "tracker"}, required=true) String scope
```

â€¢ project, is an optional qualifier for project parameters .E.g.

``` Preformatted_1



@ActionParam(value="projects", project=@Project({"Team", "Department"}), required=true) Collection<ProjectDto> projects
```

to restrict the allowed parameter values, to projects with category "Team" or "Department".

â€¢ tracker, is an optional qualifier for tracker parameters .E.g.

``` Preformatted_1



@ActionParam(value="tracker", tracker=@Tracker({"Bug", "Task"}), required=true) TrackerDto tracker
```

to restrict the allowed parameter values to trackers, where

â—¦ value, the tracker has (one of) the specified type(s) (TrackerTypeDto name).

â—¦ referring

â–ª true : Possible values are trackers (of the specified type), referring to the current tracker via a reference field (with the specified refType)

â–ª false: Possible values are trackers (of the specified type) in the current project. This is the default.

â—¦ refType, reference field name(s) as String or array of Strings . Default is any reference field.

â€¢ field, is an optional qualifier for field parameters .E.g.

``` Preformatted_1



@ActionParam(value="signer",    field=@Field({Type.text, Type.user}))   TrackerLayoutLabelDto signerField,

@ActionParam(value="signature", field=@Field(Type.text), required=true) TrackerLayoutLabelDto signatureField
```

to restrict the allowed parameter values to those tracker fields, where

â—¦ value, the field has (one of) the specified value type(s)

â—¦ refType, the field is a type=reference field, that refers to entities of (one of) the specified type(s),

â—¦ multiple, whether only fields with multiple values should be allowed (true). Default is false.

Methods annotated as @ActionCall can throw any type of [Exceptions](https://en.wikipedia.org/wiki/Exception_handling)![](../../codebeamer/images/out_336.png). Two types of exceptions have a special meaning:

â€¢ com.intland.codebeamer.event.util.VetoExceptionCan be thrown to deliberately abandon the event processing (ideally in the WorkflowPhase.Before). E.g. [Validate the user signature (password)](../../codebeamer/user_guide/824998.html#wwID0EEODZ "Validate the User Signature (Password)") will throw a VetoException, if the signature/password validation fails.

â€¢ com.intland.codebeamer.manager.workflow.ActionWarningCan be thrown to signal an action exception/failure, that should only be logged, but should not abandon the event processing. The logging Level of an ActionWarning can be

â—¦ WARNING (the default), or

â—¦ ERROR

All exceptions during an @ActionCall (except ActionWarning) will

â€¢ abort (in WorkflowPhase.Before) or

â€¢ roll back (in WorkflowPhase.After)

the processing of the triggering event!

Action configuration localization

The [Workflow Actions](../../codebeamer/user_guide/816604.html#wwID0ETM1Y "Workflow Actions") configuration GUI will show actions and custom action parameters using their

â€¢ @WorkflowAction value(name)

â€¢ @ActionParam value(name)

Via custom language resource files (see [Codebeamer](../../codebeamer/install_guide/32494.html#wwID0EO35JB "Codebeamer Localization Guide") [Localization Guide](../../codebeamer/install_guide/32494.html#wwID0EO35JB "Codebeamer Localization Guide")), you can provide language specific texts for action and parameter names. E.g. English texts in ~/CB-../tomcat/webapps/cb/WEB-INF/classes/my-ApplicationResources.properties

``` Preformatted

tracker.action.baselineCreator.label=Create a new baseline

tracker.action.baselineCreator.baselineScope.label=Scope

tracker.action.baselineCreator.baselineScope.tooltip=The scope of the new baseline

tracker.action.baselineCreator.baselineScope.tracker.label=Tracker

tracker.action.baselineCreator.baselineScope.tracker.tooltip=Create a new baseline on the current tracker

tracker.action.baselineCreator.baselineScope.project.label=Project

tracker.action.baselineCreator.baselineScope.project.tooltip=Create a new baseline on the whole project

tracker.action.baselineCreator.baselineName.label=Name

tracker.action.baselineCreator.baselineName.tooltip=The name of the new baseline

tracker.action.baselineCreator.baselineDescription.label=Description

tracker.action.baselineCreator.baselineDescription.tooltip=The description of the new baseline
```

E.g. German texts in ~/CB-../tomcat/webapps/cb/WEB-INF/classes/my-ApplicationResources_de.properties

``` Preformatted

tracker.action.baselineCreator.label=Den aktuellen Versionsstand sichern

tracker.action.baselineCreator.baselineScope.label=Umfang

tracker.action.baselineCreator.baselineScope.tooltip=Der Umfang des neuen Versionsstands

tracker.action.baselineCreator.baselineScope.tracker.label=Tracker

tracker.action.baselineCreator.baselineScope.tracker.tooltip=Sichere den Versionsstand des aktuellen Trackers

tracker.action.baselineCreator.baselineScope.project.label=Projekt

tracker.action.baselineCreator.baselineScope.project.tooltip=Sichere den Versionstands des kompletten Projekts

tracker.action.baselineCreator.baselineName.label=Name

tracker.action.baselineCreator.baselineName.tooltip=Der Name des neuen Versionstands

tracker.action.baselineCreator.baselineDescription.label=Beschreibung

tracker.action.baselineCreator.baselineDescription.tooltip=Die Beschreibung des neuen Versionstands
```

The resource name for label and tooltip of a workflow action is:

â€¢ tracker.action.\<name\>.label

â€¢ tracker.action.\<name\>.tooltip

and the resource name for label and tooltip of a workflow action parameter is:

â€¢ tracker.action.\<name\>.\<param\>.label

â€¢ tracker.action.\<name\>.\<param\>.tooltip

and the resource name for label and tooltip of a workflow action choice parameter option is:

â€¢ tracker.action.\<name\>.\<param\>.\<option\>.label

â€¢ tracker.action.\<name\>.\<param\>.\<option\>.tooltip

where \<name\> is the @WorkflowAction value(name), \<param\> is the @ActionParam value(name) and \<option\> is the name of a choice parameter option.

Context specific actions

If your custom workflow action is only applicable in a specific context, e.g. only for trackers/items of a specific type, then the implementing class should declare an additional predicate/method annotated with @ActionPredicate:

``` Preformatted



import com.intland.codebeamer.manager.workflow.ActionPredicate;

import com.intland.codebeamer.persistence.dto.TrackerTypeDto;



@WorkflowAction(value="scmChangeFileZipper", iconUrl="/images/cvs_view.gif")

public class ScmChangeFileZipper {



   @ActionPredicate

   public boolean isApplicable(TrackerTypeDto type) {

      return TrackerTypeDto.isTrackerType(type);

   }



   ...

}
```

Methods annotated with @ActionPredicate must be

â€¢ Public

â€¢ [Deterministic](https://en.wikipedia.org/wiki/Deterministic_algorithm)![](../../codebeamer/images/out_336.png)

â€¢ [Stateless](https://en.wikipedia.org/wiki/Stateless_protocol)![](../../codebeamer/images/out_336.png)

â€¢ [Thread-safe](https://en.wikipedia.org/wiki/Thread_safety)![](../../codebeamer/images/out_336.png)

â€¢ Return boolean true if the action is applicable, false otherwise.

The method must declare parameters for all required context information, that it needs to make it's decision. The following context information is available:

â€¢ ProjectDto is the project, where to configure workflow actions

â€¢ TrackerDto is the tracker, where to configure workflow actions

â€¢ TrackerTypeDto is the type of the tracker, where to configure workflow actions

â€¢ TrackerTypeDto.Kind is the kind of tracker, where to configure workflow actions

â—¦ Tracker for work items

â—¦ Category for configuration items

â—¦ Repository for source code commits/pushs

Deploying workflow actions

To deploy your custom workflow action, the Java code must be compiled and the resulting \*.class file must be uploaded to the appropriate sub-directory under ~/CB-.../tomcat/webapps/cb/WEB-INF/classes/..., where the sub-directory is the equivalent of the action's package name. If you have multiple custom actions (along with custom Wiki Plugins, etc.), you may choose to pack all your custom classes (along with your custom language resource files) into one Java archive (\*.jar) and put that into ~/CB-.../tomcat/webapps/cb/WEB-INF/lib. For actions not under com.intland.codebeamer, or not annotated as [@Component](http://docs.spring.io/spring-framework/docs/3.2.15.RELEASE/javadoc-api/org/springframework/stereotype/Component.html)![](../../codebeamer/images/out_336.png), you must also provide extra [\<bean\> configurations](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/beans.html)![](../../codebeamer/images/out_336.png) in

``` Preformatted

~/CB-../tomcat/webapps/cb/WEB-INF/classes/my-ApplicationContext.xml
```

Finally you have to restart Codebeamer, for your newly deployed actions to get loaded.

Was this helpful?

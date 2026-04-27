# Listener API

_Source HTML: 4420193.html_

Listener API

This section is about Listener API.

[TABLE]

Codebeamer Listener API

The Codebeamer server internally has a mechanism for [dispatching](https://en.wikipedia.org/wiki/Event_(computing)) entity lifecycle [Events](https://en.wikipedia.org/wiki/Event_(computing)) to registered [Listeners](https://en.wikipedia.org/wiki/Observer_pattern).

Events

The protocol by which [events](https://en.wikipedia.org/wiki/Event_(computing)) are communicated, is defined via entity specific [Java](https://en.wikipedia.org/wiki/Java_(programming_language)) [interfaces](https://en.wikipedia.org/wiki/Interface_(computer_science)), where each type of [event](https://en.wikipedia.org/wiki/Event_(computing)) is represented as a [method](https://en.wikipedia.org/wiki/Method_signature).

E.g. The interface, to communicate Project lifecycle events, such as:

â€¢ Creating a new project.

â€¢ Updating or Removing an existing project.

``` Preformatted
public interface ProjectListener extends EventListener {
    /**
     * This method gets called when a new project is created.
     * The {@link BaseEvent#getSource()} is the newly created project
     * @throws VetoException if the listener wishes the change to be rolled back.
     */
    default void projectCreated(BaseEvent<ProjectDto,Void,Void event) throws VetoException {}

    /**
     * This method gets called when a project is updated.
     * The {@link BaseEvent#getSource()} is the new/updated project state
     * The {@link BaseEvent#getSecondarySource()} is the old project state before the update
     * @param event contains the "new" state as "source" and the "old" state as "secondarySource", so you have access to both.
     * @throws VetoException if the listener wishes the change to be rolled back.
     */
    default void projectUpdated(BaseEvent<ProjectDto,ProjectDto,Void event) throws VetoException {}

    /**
     * This method gets called when a project is deleted.
     * The {@link BaseEvent#getSource()} is the deleted project
     * @throws VetoException if the listener wishes the change to be rolled back.
     */
    default void projectDeleted(BaseEvent<ProjectDto,Void,Void event) throws VetoException {}

    /**
     * This method gets called when the daily project statistics are built (typically daily once a night).
     * The {@link BaseEvent#getSource()} is the project the statistics of which is to be built
     * The {@link BaseEvent#getSecondarySource()} is the statistics anchor date.
     * The {@link BaseEvent#getData()} are the {@link DailyProjectStatsDto}, but only in the post event notification.
     * @throws VetoException if the listener wishes not to build statistics or this project.
     * @since CB-6.0
     */
    default void projectDailyStatistics(BaseEvent<ProjectDto,Date,DailyProjectStatsDto event) throws VetoException {}

    /**
     * This method gets called when a user requested to join a project.
     * The {@link BaseEvent#getSource()} is the project where the {@link BaseEvent#getUser()} wants to join
     * The {@link BaseEvent#getSecondarySource()} is the comment of the user for the join request
     * @param event
     * @throws VetoException
     */
    default void userJoinRequested (BaseEvent<ProjectDto,String,Void event) throws VetoException {}

    /**
     * This method gets called when a project join request was accepted.
     * The {@link BaseEvent#getSource()} is the project where the join was accepted by the {@link BaseEvent#getUser()}
     * The {@link BaseEvent#getSecondarySource()} is the comment of the user who accepted the join
     * The {@link BaseEvent#getData()} is the user whose join request was accepted.
     * @param event
     * @throws VetoException
     */
    default void userJoinAccepted (BaseEvent<ProjectDto,String,UserDto event) throws VetoException {}

    /**
     * This method gets called when a project join request was rejected
     * The {@link BaseEvent#getSource()} is the project where the join was rejected by the {@link BaseEvent#getUser()}
     * The {@link BaseEvent#getSecondarySource()} is the comment of the user who rejected the join
     * The {@link BaseEvent#getData()} is the user whose join request was rejected.
     * @param event
     * @throws VetoException
     */
    default void userJoinRejected (BaseEvent<ProjectDto,String,UserDto event) throws VetoException {}
}
```

Information about the [event](https://en.wikipedia.org/wiki/Event_(computing))![](../../codebeamer/images/out_336.png) is passed as [method](https://en.wikipedia.org/wiki/Method_signature)![](../../codebeamer/images/out_336.png) parameters, typically in form of a [generic](https://en.wikipedia.org/wiki/Generics_in_Java)![](../../codebeamer/images/out_336.png)BaseEvent object which carries entity and event specific information:

â€¢ request

The [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol)![](../../codebeamer/images/out_336.png) Servlet request which triggered the event.

â€¢ user

The Codebeamer user which made the request.

â€¢ source

The entity, the event is about:

â€¢ secondarySource

An optional second entity involved in this event

â€¢ data

Any optional additional event specific data

â€¢ preEvent

Whether this is the notification before the underlying actual lifecycle operation is performed (true) or the notification after the lifecycle operation was executed successfully (false)

Any entity lifecycle [event](https://en.wikipedia.org/wiki/Event_(computing))![](../../codebeamer/images/out_336.png), if not stated otherwise, is communicated twice:

â€¢ Before the actual lifecycle operation is performed (preEvent == true):

In this phase, the entity object (e.g. ProjectDto) passed as source is writable, allowing the [listeners](https://en.wikipedia.org/wiki/Observer_pattern)![](../../codebeamer/images/out_336.png) to

â—¦ Validate and even Modify the entity object

â—¦ Reject the intended lifecycle operation by throwing a VetoException with some explanatory message.

â€¢ After the actual lifecycle operation was successfully executed (preEvent == false):

Please note that if the execution of a lifecycle operation was vetoed (see above) or has failed, there will be no post notification!

This phase will typically be used, to publish the event externally, e.g. by sending an appropriate notification email to registered subscribers (see Default Listeners below):

â—¦ Modifications to the entity object are no longer possible!

â—¦ A VetoException thrown in this phase will be ignored!

All [event](https://en.wikipedia.org/wiki/Event_(computing))![](../../codebeamer/images/out_336.png) communication occurs

â€¢ [synchronously](https://en.wikipedia.org/wiki/Synchronisation)![](../../codebeamer/images/out_336.png) and

â€¢ within the lifecycle operation's [transaction](https://en.wikipedia.org/wiki/Transaction_processing)![](../../codebeamer/images/out_336.png),

therefore [runtime](https://en.wikipedia.org/wiki/Runtime_(program_lifecycle_phase))![](../../codebeamer/images/out_336.png) [exceptions](https://en.wikipedia.org/wiki/Exception_handling)![](../../codebeamer/images/out_336.png) during [listener](https://en.wikipedia.org/wiki/Observer_pattern)![](../../codebeamer/images/out_336.png) notification will cause a [transaction](https://en.wikipedia.org/wiki/Transaction_processing)![](../../codebeamer/images/out_336.png) [rollback](https://en.wikipedia.org/wiki/Transaction_processing)![](../../codebeamer/images/out_336.png) !

Listing

Here is a listing of all Codebeamer [listener](https://en.wikipedia.org/wiki/Observer_pattern)![](../../codebeamer/images/out_336.png) [interfaces](https://en.wikipedia.org/wiki/Interface_(computer_science))![](../../codebeamer/images/out_336.png) from package com.intland.codebeamer.event in alphabetic order, including their communicated [events](https://en.wikipedia.org/wiki/Event_(computing))![](../../codebeamer/images/out_336.png):

â€¢ ArtifactListener

â—¦ artifactCreated

â—¦ artifactUpdated

â—¦ artifactDeleted

â—¦ artifactOpened

â€¢ AssociationListener

â—¦ associationCreated

â—¦ associationUpdated

â—¦ associationDeleted

â€¢ [FileUploadListener](../../codebeamer/developers_guide/7101162.html#wwID0EGSNFB "File Upload Listener") (CB-9.5 and newer)

â—¦ fileUploaded

â€¢ ProjectListener

â—¦ projectCreated

â—¦ projectUpdated

â—¦ projectDeleted

â—¦ projectDailyStatistics

â—¦ userJoinRequested

â—¦ userJoinAccepted

â—¦ userJoinRejected

â€¢ RoleListener

â—¦ roleCreated

â—¦ roleUpdated

â—¦ roleDeleted

â€¢ ScmListener

â—¦ repositoryCreated

â—¦ repositoryUpdated

â—¦ repositoryDeleted

â—¦ repositorySynchronized

â—¦ changeSetCommitted

â€¢ TrackerItemListener

â—¦ trackerItemCreated

â—¦ trackerItemUpdated

â—¦ trackerItemRemoved

â—¦ trackerItemDeleted

â—¦ trackerItemEscalated

â—¦ attachmentAdded

â—¦ attachmentUpdated

â—¦ attachmentRemoved

â€¢ TrackerListener

â—¦ trackerCreated

â—¦ trackerUpdated

â—¦ trackerDeleted

â€¢ [TrackerSynchronizationListener](../../codebeamer/developers_guide/8621505.html#wwID0EEFOFB "Tracker Synchronization Listener") (CB-10.0 and newer)

â—¦ trackerSynchronizationConfigured

â—¦ trackerSynchronizationRemoved

â—¦ trackerSynchronized

â€¢ UserListener

â—¦ userCreated

â—¦ userUpdated

â—¦ userDeleted

â€¢ WorkflowListener

â—¦ transitionTaken

Please refer to the documentation of a specific entity [listener](https://en.wikipedia.org/wiki/Observer_pattern)![](../../codebeamer/images/out_336.png) [interface](https://en.wikipedia.org/wiki/Interface_(computer_science))![](../../codebeamer/images/out_336.png) [method](https://en.wikipedia.org/wiki/Method_signature)![](../../codebeamer/images/out_336.png) (= [event](https://en.wikipedia.org/wiki/Event_(computing))![](../../codebeamer/images/out_336.png)), to see what actual event information is provided.

Listeners

A Codebeamer [Event](https://en.wikipedia.org/wiki/Event_(computing))![](../../codebeamer/images/out_336.png) [Listener](https://en.wikipedia.org/wiki/Observer_pattern)![](../../codebeamer/images/out_336.png) is a [Java](https://en.wikipedia.org/wiki/Java_(programming_language))![](../../codebeamer/images/out_336.png) [class](https://en.wikipedia.org/wiki/Class_(computer_programming))![](../../codebeamer/images/out_336.png) that implements one or more [listener interfaces](https://en.wikipedia.org/wiki/Interface_(computer_science))![](../../codebeamer/images/out_336.png).

There can be any number of [Listeners](https://en.wikipedia.org/wiki/Observer_pattern)![](../../codebeamer/images/out_336.png) for the same [event](https://en.wikipedia.org/wiki/Event_(computing))![](../../codebeamer/images/out_336.png), or none at all.

All appropriate [Listeners](https://en.wikipedia.org/wiki/Observer_pattern)![](../../codebeamer/images/out_336.png) will be called

â€¢ Sequentially (in no defined order),

â€¢ [synchronously](https://en.wikipedia.org/wiki/Synchronisation)![](../../codebeamer/images/out_336.png) and

â€¢ Within the [transaction](https://en.wikipedia.org/wiki/Transaction_processing)![](../../codebeamer/images/out_336.png) of the lifecycle operation.

Therefore

â€¢ [Uncaught](https://en.wikipedia.org/wiki/Exception_handling#Uncaught_exceptions)![](../../codebeamer/images/out_336.png) [exceptions](https://en.wikipedia.org/wiki/Exception_handling)![](../../codebeamer/images/out_336.png) during [listener](https://en.wikipedia.org/wiki/Observer_pattern)![](../../codebeamer/images/out_336.png) invocation will cause a [transaction](https://en.wikipedia.org/wiki/Transaction_processing)![](../../codebeamer/images/out_336.png) [rollback](https://en.wikipedia.org/wiki/Transaction_processing)![](../../codebeamer/images/out_336.png), and

â€¢ Inefficient listener implementations will have negative effects on the performance of the triggering lifecycle operation!

Default Listeners

Codebeamer includes a set of default [Listeners](https://en.wikipedia.org/wiki/Observer_pattern)![](../../codebeamer/images/out_336.png) in the com.intland.codebeamer.event.impl package.

These default listeners are responsible for sending notification emails about specific events to a dedicated audience:

â€¢ \<bean id="defaultUserListener" class="com.intland.codebeamer.event.impl.DefaultUserListener" /\>

â—¦ userCreated

â–ª user_created_notification_email\_\[subject\|body\].vm

â—¦ userUpdated

â–ª user_activated_confirmation_email\_\[subject\|body\].vm

â€¢ \<bean id="defaultProjectListener" class="com.intland.codebeamer.event.impl.DefaultProjectListener" /\>

â—¦ projectCreated

â–ª project_created_notification_email\_\[subject\|body\].vm

â—¦ userJoinRequested

â–ª project_join_requested_notification_email\_\[subject\|body\].vm

â—¦ userJoinAccepted

â–ª project_join_accepted_notification_email\_\[subject\|body\].vm

â—¦ userJoinRejected

â–ª project_join_rejected_notification_email\_\[subject\|body\].vm

â€¢ \<bean id="defaultArtifactListener" class="com.intland.codebeamer.event.impl.DefaultArtifactListener" /\>

â—¦ artifactCreated

â–ª \[artifact\|wikipage\]\[\_comment\]\_created_notification_email\_\[subject\|body\].vm

â—¦ artifactUpdated

â–ª \[artifact\|wikipage\]\[\_comment\]\_updated_notification_email\_\[subject\|body\].vm

â—¦ artifactDeleted

â–ª \[artifact\|wikipage\]\[\_comment\]\_deleted_notification_email\_\[subject\|body\].vm

â—¦ artifactOpened

â–ª \[artifact\|wikipage\]\_opened_notification_email\_\[subject\|body\].vm

â€¢ \<bean id="defaultAssociationListener" class="com.intland.codebeamer.event.impl.DefaultAssociationListener" /\>

â—¦ associationCreated

â–ª tracker_item_association_created_notification_email\_\[subject\|body\].vm

â€¢ \<bean id="defaultScmListener" class="com.intland.codebeamer.event.impl.DefaultScmListener"/\>

â—¦ changeSetCommitted

â–ª scc_modification_committed_notification_email\_\[subject\|body\].vm

â—¦ repositorySynchronized

â–ª scm_checkout_finished_email\_\[subject\|body\].vm

â€¢ \<bean id="defaultTrackerItemListener" class="com.intland.codebeamer.event.impl.DefaultTrackerItemListener"/\>

â—¦ trackerItemCreated

â–ª \[tracker_item\|pull_request\]\_created_notification_email\_\[subject\|body\].vm

â—¦ trackerItemUpdated

â–ª \[tracker_item\|pull_request\]\_updated_notification_email\_\[subject\|body\].vm

â—¦ trackerItemEscalated

â–ª tracker_item_escalated_notification_email\_\[subject\|body\].vm

â—¦ attachmentAdded

â–ª tracker_item\_\[attachment\|comment\]\_created_notification_email\_\[subject\|body\].vm

The [Velocity templates](https://en.wikipedia.org/wiki/Apache_Velocity)![](../../codebeamer/images/out_336.png) for the email subject and body are located in: ~/CB-../tomcat/webapps/cb/config/templates/email.

To replace a default listener, you must add a [\<bean\> configuration](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/beans.html)![](../../codebeamer/images/out_336.png) for your extended/custom version, with the same id than the default listener, to ~/CB-../tomcat/webapps/cb/WEB-INF/classes/my-ApplicationContext.xml.

Custom Listeners

The [package](https://en.wikipedia.org/wiki/Java_package)![](../../codebeamer/images/out_336.png) of your custom [Listener](https://en.wikipedia.org/wiki/Observer_pattern)![](../../codebeamer/images/out_336.png) [class](https://en.wikipedia.org/wiki/Class_(computer_programming))![](../../codebeamer/images/out_336.png) should be a sub-package of com.intland.codebeamer.event.impl.

You can use any package name, but when using a sub-package of com.intland.codebeamer, your [Listener](https://en.wikipedia.org/wiki/Observer_pattern)![](../../codebeamer/images/out_336.png) can be automatically detected and deployed by the [Component](http://docs.spring.io/spring-framework/docs/3.2.15.RELEASE/javadoc-api/org/springframework/stereotype/Component.html)![](../../codebeamer/images/out_336.png) scan during Codebeamer startup.

E.g. A sample ProjectListener implementation:

``` Preformatted

package com.intland.codebeamer.event.impl.sample;

import org.springframework.stereotype.Component;

import com.intland.codebeamer.event.ProjectListener;


@Component("exampleProjectListener")

public class ExampleProjectListener implements ProjectListener {


}
```

Unless you want to replace a Default Listener (see above) with an extended/custom version, you must not

â€¢ Derive custom listeners from Default Listeners

â€¢ Re-use the [class](https://en.wikipedia.org/wiki/Class_(computer_programming))![](../../codebeamer/images/out_336.png) name of Default Listeners

â€¢ Re-use the [Component name](http://docs.spring.io/spring-framework/docs/3.2.15.RELEASE/javadoc-api/org/springframework/stereotype/Component.html)![](../../codebeamer/images/out_336.png)/ [\<bean id\>](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/beans.html)![](../../codebeamer/images/out_336.png) of Default Listeners

If a [Listener](https://en.wikipedia.org/wiki/Observer_pattern)![](../../codebeamer/images/out_336.png) [class](https://en.wikipedia.org/wiki/Class_(computer_programming))![](../../codebeamer/images/out_336.png) needs access to other Codebeamer [APIs](https://en.wikipedia.org/wiki/Application_programming_interface)![](../../codebeamer/images/out_336.png), it should simply declare appropriate [@Autowired](http://docs.spring.io/spring-framework/docs/3.2.15.RELEASE/javadoc-api/org/springframework/beans/factory/annotation/Autowired.html)![](../../codebeamer/images/out_336.png) variables, e.g.

``` Preformatted

package com.intland.codebeamer.event.impl.sample;


import org.springframework.stereotype.Component;

import com.intland.codebeamer.event.ProjectListener;

import com.intland.codebeamer.manager.ProjectManager;


@Component("exampleProjectListener")

public class ExampleProjectListener implements ProjectListener {


   @Autowired

   private ProjectManager projectManager;


   ...

}
```

Although this implementation compiles, it is still useless, because it does not address any [Event](https://en.wikipedia.org/wiki/Event_(computing))![](../../codebeamer/images/out_336.png) yet.

In order to do so, we must [override](https://en.wikipedia.org/wiki/Method_overriding)![](../../codebeamer/images/out_336.png) the appropriate [method](https://en.wikipedia.org/wiki/Method_signature)![](../../codebeamer/images/out_336.png), e.g.

``` Preformatted

package com.intland.codebeamer.event.impl.sample;


import org.springframework.stereotype.Component;


import com.intland.codebeamer.event.BaseEvent;

import com.intland.codebeamer.event.ProjectListener;

import com.intland.codebeamer.event.util.VetoException;

import com.intland.codebeamer.persistence.dto.ProjectDto;


@Component("exampleProjectListener")

public class ExampleProjectListener implements ProjectListener {


    @Override

    public void projectCreated(BaseEvent<ProjectDto, Void, Void> event) throws VetoException {

        ProjectDto project = event.getSource();


        if (event.isPreEvent() && project.getCategoryReference() == null) {

            throw new VetoException("Each project must have a category!");

        }

    }



}
```

In CB-10.1 and newer, you only need to [override](https://en.wikipedia.org/wiki/Method_overriding)![](../../codebeamer/images/out_336.png) the methods for the [events](https://en.wikipedia.org/wiki/Event_(computing))![](../../codebeamer/images/out_336.png) you want to address. Other events are ignored by default.

[Add users as project administrators to each newly created project](../../codebeamer/developers_guide/10003941.html#wwID0EDQOFB "Add Users as Project Administrators to Each Newly Created Project") is another example of a ProjectListener.

And [here](../../codebeamer/developers_guide/10003941.html#wwID0EDQOFB "Add Users as Project Administrators to Each Newly Created Project") is an example of a FileUploadListener.

Java IDE

Developing a custom [Listener](https://en.wikipedia.org/wiki/Observer_pattern) [class](https://en.wikipedia.org/wiki/Class_(computer_programming)) in [Java](https://en.wikipedia.org/wiki/Java_%28programming_language%29) requires the supported Java version or newer Standard Edition (SE) [Java Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (JDK) plus the following frameworks/libraries:

[TABLE]

You also need cb-\<version\>.jar and cb-common-\<version\>.jar from the ~/CB-../tomcat/webapps/cb/WEB-INF/lib directory of the Codebeamer installation where you want to deploy your listener.

Deployment

To deploy your custom [Listener](https://en.wikipedia.org/wiki/Observer_pattern)![](../../codebeamer/images/out_336.png) [class](https://en.wikipedia.org/wiki/Class_(computer_programming))![](../../codebeamer/images/out_336.png), the Java code must be compiled and the resulting \*.class files must be uploaded to the appropriate sub-directory under ~/CB-.../tomcat/webapps/cb/WEB-INF/classes/... on your Codebeamer server, where the sub-directory is the equivalent of the extension's package name.

If you have multiple custom listeners, you may choose to pack all your custom classes into one Java archive (\*.jar) and put that into ~/CB-.../tomcat/webapps/cb/WEB-INF/lib.

For [Listener](https://en.wikipedia.org/wiki/Observer_pattern)![](../../codebeamer/images/out_336.png) [classes](https://en.wikipedia.org/wiki/Class_(computer_programming))![](../../codebeamer/images/out_336.png) not under com.intland.codebeamer, or not annotated as [@Component](http://docs.spring.io/spring-framework/docs/3.2.15.RELEASE/javadoc-api/org/springframework/stereotype/Component.html)![](../../codebeamer/images/out_336.png), you must also provide extra [\<bean\> configurations](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/beans.html)![](../../codebeamer/images/out_336.png) in

``` Preformatted
~/CB-../tomcat/webapps/cb/WEB-INF/classes/my-ApplicationContext.xml
```

Finally you have to restart Codebeamer, for your newly deployed Listeners to get loaded.

[TABLE]

Utils

GlobalTypeFacade (utils for shared fields/global types)

Codebeamer has a utility class GlobalTypeFacade in the com.intland.codebeamer.facade package for global types (shared fields) with the following methods:

â€¢ Map\<String, Integer\> getGlobalTypeNameToFieldIdMap(Integer trackerId) - To get the map of tracker field IDs by global type name for a tracker.

â€¢ Optional\<Object\> getGlobalTypeValue(String globalTypeNameOrId, TrackerItemDto item, TrackerItemDto originalItem) throws GlobalTypeNotFoundException - To get the value of global type in an item.

Optional originalItem parameter is used to check whether the current item is the same as the original (persisted) item (contains all the references). If not, it gets reloaded from cache.

â€¢ Optional\<TrackerLayoutLabelDto\> getFieldByGlobalTypeNameOrId(String globalTypeNameOrId, Integer trackerId) - To get the tracker field by global type name or ID.

â€¢ Optional\<GlobalTypeDto\> findGlobalTypeById(UserDto user, Integer id) - To find a global type by its ID.

â€¢ Optional\<GlobalTypeDto\> findGlobalTypeByName(UserDto user, String globalTypeName) - To find a global type by its name.

Frequently Asked Questions

â€¢ What should I do in the event handlers that are insignificant for me, but which I am forced to implement?

You can simply leave those method bodies empty, it has no side-effects at all.

â€¢ Can I safely override the default listeners shipped with Codebeamer?

No. Codebeamer relies on actively using its own listeners to implement several mechanisms. Disabling the default listeners might result in undefined behavior and data failure.

â€¢ Is the order of the listeners calls defined?

No, there is absolutely no guarantee for which order they receive the notifications. Please do not rely on this.

â€¢ If a listener vetoes an operation, will the other listeners get any kind of notification about this?.

No. If the listeners are normally notified in this order A, B, C, D and B vetoes the operation, then:

â€¢ A will not know that B vetoed it.

â€¢ C and D will not be called at all.

This is a design decision to keep the behavior simple, but powerful enough for most real-life applications.

Was this helpful?

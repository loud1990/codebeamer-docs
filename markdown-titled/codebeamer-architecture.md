# Codebeamer Architecture

_Source HTML: 2732969.html_

Codebeamer Architecture

Introduction

This document describes the architecture and major components of Codebeamer ALM.

Overview

![](../../codebeamer/images/2732969_graph_28304aab-8eb5-4455-a388-eb082e811903.png)

Architecture details

![](../../codebeamer/images/2732969_graph_529c6259-d0b9-4eb6-998f-9a2920fe1057.png)

Codebeamer: Architecture and Components

Codebeamer ALM is a layered web application that is built using several industry-proven technologies. The platform uses several open source frameworks. Codebeamer consists of the following main layers and components:

â€¢ A web container: Apache Tomcat.

â€¢ Security Layer: Authentication and authorization.

â€¢ Codebeamer core services:

â—¦ Searching and Reporting.

â—¦ Workflow engine.

â—¦ Wiki engine.

â—¦ Event engine.

â—¦ SCM Management.

â—¦ Document Management.

A web container: Apache Tomcat

Since it is a web application, users working with Codebeamer ALM are using their web browsers. Codebeamer uses an Apache Tomcat web server as the container to process web request from users.

Web requests are handled by the web controllers using the [Spring Model-View-Controller](http://projects.spring.io/spring-framework/)![](../../codebeamer/images/out_336.png) framework. For more complex scenarios, [Spring WebFlow](http://projects.spring.io/spring-webflow/)![](../../codebeamer/images/out_336.png) is used. These controllers are combined with the industry-standard JSP pages. When the content is independent from web requests, [Apache Velocity](http://velocity.apache.org/)![](../../codebeamer/images/out_336.png) is used to serve the HTML content or for example to render wiki plugins or emails.

The components of the application are managed by the most popular open source framework: [Spring](https://projects.spring.io/spring-framework/)![](../../codebeamer/images/out_336.png)

The web container also features functionality for accessing data managed by Codebeamer ALM remotely, using an open [REST API](../../codebeamer/developers_guide/117612.html#wwID0EB2IEB "REST API (v1)"). This can be used to build custom applications to extend Codebeamer ALM with, or to build custom integrations with other systems or external components.

Security Layer

Security is a very important factor of enterprise applications such as Codebeamer ALM. Security features are critical to control who can access what information in the system, and to control what operations are allowed for each user.

Therefore, security is handled through the application starting from a top level Security layer. This layer handles Authentication (e.g. answers the question Who are you?), and the Authorization of each user (What are you allowed to do?). This is the first line of the defense over the web controller layer. Combined with the various security and permission checks implemented throughout the core of Codebeamer ALM, this gives perfect confidence over security and access control.

Security is configured throughout the application on various levels: system administrators can configure global security Groups for users which can be detailed (down to projects by Project Managers using Roles). Various permission tokens can be granted to these entities (Groups/Roles/Users). By checking the existence of such tokens, the system can decide if the user is permitted to view certain pieces of information, or to execute certain actions. For more details see: [Basics: Projects, Roles, Groups, Members and Users](../../codebeamer/user_guide/11121.html#wwID0EPSEO "Basics: Projects, Roles, Groups, Members and Users").

Codebeamer ALM Core

Codebeamer's core is built as a traditional layered architecture, where the top level is a set of manager services covering the various functional areas of the application (such as a manager service for Tracker operations, or a manager service for Test Management). Each manager service is communicating with various [DAO](https://en.wikipedia.org/wiki/Data_access_object)![](../../codebeamer/images/out_336.png) layers and is storing data in SQL databases.

Data is modelled through traditional [DTOs](https://en.wikipedia.org/wiki/Data_transfer_object)![](../../codebeamer/images/out_336.png), which are mapped to SQL database tables models using custom SQL statements. These SQL/DAO layers are carefully crafted for optimal performance. These are combined with efficient caching, lazy and paged fetching of data. Managers and DAOs are taking care of the security/permissions aspects of the application on several layers.

History, Auditing and complete Traceability

Codebeamer ALM is designed to keep track of each item's history of changes, both in terms of content and meta data (e.g. information about when and who made the change). Therefore, users can see what happened to all work items in the past and can compare versions or even go back to certain steps in the artifact's history. This helps keep track of changes and verify the most valuable data in the system. Relying on this feature, compliance audits can simply verify what is and has been happening to the requirements, test cases, and all other work items.

Traceability on the other hand provides an overview of the impact of any desired change by tracing the dependencies between all entities in the system.

User Management and LDAP/Active Directory

Codebeamer ALM contains a [User Management](../../codebeamer/admin_guide/86294.html#wwID0EN2NBB "Managing Users and User Groups") module which is used as a central component for security. The system's users are fully managed within Codebeamer ALM, where the concepts of Groups, Roles, and Permissions enable to control what actions individual users can perform.

For many enterprises there is a need for central User Management, which is also supported by Codebeamer ALM via synchronizing [LDAP/Active Directory services](../../codebeamer/admin_guide/937780.html#wwID0EFZTBB "Synchronizing LDAP/Active Directory Groups")

Searching and Reporting

Codebeamer ALM implements several techniques to allow users to efficiently find any information they need. These are:

â€¢ [Full text search](../../codebeamer/user_guide/11122.html#wwID0ETXCT "Searching") which is using [Lucene](https://lucene.apache.org/core/)![](../../codebeamer/images/out_336.png) technology combined with the background indexing of all documents, wiki pages, SCM information, Work item data, and more. All this makes efficient searching possible.

â€¢ A [Report engine](../../codebeamer/user_guide/1810071.html#wwID0ETGVS "Reports") which helps customers build detailed reports.

â€¢ Aspecial query language and query build called [cbQL](../../codebeamer/user_guide/1810071.html#wwID0ETGVS "Reports"). cBQL makes it possible to build queries to quickly find any data in the low-level SQL backend.

Workflow engine

Codebeamer ALM's core contains a custom-built workflow engine. This engine allows users to add and customize [Workflows](../../codebeamer/user_guide/ug_tracker_workflows.html#wwID0EF54T "Workflows") for requirements or other work items. The standard workflows that come with Codebeamer ALM out of the box are highly [customizable](../../codebeamer/user_guide/835268.html#wwID0E4TPZ "Tracker Workflow"). This workflow engine is automatically triggered when a work item's status is changed, and enables users to [automate](../../codebeamer/user_guide/816604.html#wwID0ETM1Y "Workflow Actions") various processes.

Wiki engine with Wiki plugins

In order to make sure the developed product is of high quality and fits user specifications, the requirements descriptions also need to be complex and rich. Wikis provide an easy way/markup/syntax to write complex pages quickly. Codebeamer ALM includes a powerful Wiki engine based on a fork of [JSPWiki](https://jspwiki.apache.org/)![](../../codebeamer/images/out_336.png). The rich [Wiki Content](../../codebeamer/user_guide/8730.html#wwID0E2SOR "Wiki Markup and Plugins") can be displayed in a versatile way within Codebeamer ALM. The Wiki engine will render and transform the contents of any wiki page to real HTML pages so that they may be simply viewed in browsers.

The Wikis are used for example to:

â€¢ Write requirements specifications in wiki text using our built-in [WYSIWYG editor based on JSPWiki](https://www.tinymce.com/)![](../../codebeamer/images/out_336.png). Images, tables, etc. can also be included.

â€¢ Codebeamer includes a complete [Wiki](../../codebeamer/user_guide/11104.html#wwID0EN2LQ "Wiki")

â€¢ Wikis' functionality may be extended by [adding custom Wiki plugins](../../codebeamer/developers_guide/566240.html#wwID0EZUOFB "Wiki API")

Event engine

Any changes in work items, wiki pages, or other artifacts within Codebeamer ALM (whether due to user actions or system automation events) triggers internal events in Codebeamer's core. These events may then be used by the system to send notification emails to the affected user(s), to update the affected artifact's history, or to enable communication between system components.

The Event engine may be customized, so in case custom automation processes or synchronization with external systems are necessary, [Custom event listeners](../../codebeamer/developers_guide/4420193.html#wwID0EDPGFB "Listener API") can simply be written. The content of [standard notification emails](../../codebeamer/install_guide/12427.html#wwID0EQP4JB "Customizing Notification Emails") sent by Codebeamer ALM can also be simply customized.

Background jobs

As with any complex and large system, sometimes Codebeamer ALM must perform periodical cleanups, scheduled jobs, or other time-consuming background processes. These are performed by the built-in Scheduler/Job engine. Some examples are:

â€¢ Sending automated/scheduled [Reports](../../codebeamer/user_guide/ug_report_jobs.html#wwID0EEXXS "Report Jobs") via email

â€¢ [Reindexing](../../codebeamer/admin_guide/86296.html#wwID0EDL2BB "Maintenance: Search (Indexes), Documents, Version Control Repositories") missing Documents/Changes etc in the system

â€¢ Processing [incoming emails or email replies](../../codebeamer/user_guide/18831.html#wwID0EIB6S "Email Integration: Sending Emails to Codebeamer") sent by users.

SCM Management: Managed Repositories and SCMLoop

Codebeamer's [Managed Repository technology](../../codebeamer/user_guide/8728.html#wwID0EUTT4 "Using Managed Subversion, Git & Mercurial Repositories") provides an easy-to-use, consistent, provider-independent repository management tool with project-, group- and role-based administration capabilities, across multiple repositories.

Managed Repository features:

â€¢ Role-based repository access (read/write) configuration on the project and directory level (directory level is currently available only with Subversion)

â€¢ Change management, issue and change association for process enforcement

â€¢ Associations between commits and tracker items

â€¢ Repository user/password maintenance and authentication

â€¢ Source code browsing with history and diff information

â€¢ Commit browsing (who modified what and when)

â€¢ Email notifications on commits

â€¢ Commit statistics with trends

It is also possible to integrate Codebeamer ALM with external repositories which are not managed directly by the system. This requires that the external repository is instrumented by [SCMLoop](../../codebeamer/install_guide/8737.html#wwID0ERNOJB "Post-installation Configuration"), a special hook software.

SQL databases

Codebeamer ALM uses an SQL database for storing most of its model data. Currently [PostgreSQL and Oracle databases](../../codebeamer/install_guide/8689.html#wwID0EEA2HB "Installing Codebeamer") are supported.

The Codebeamer core automatically manages the various database aspects like schema installation and upgrades, indexing, query optimization, caching, and transactions. The platform's built-in [cbQL](../../codebeamer/user_guide/1810071.html#wwID0ETGVS "Reports") domain-specific language can be used to query SQL data easily. This engine translates simple cbQL queries to native SQL queries to ensure security. Codebeamer ALM uses database transactions for data consistency in the repository. Using Oracle database systems all work items, attachments, documents, and wiki content can be archived in the database (default setting).

For the best performance, the database system and Codebeamer ALM should be configured to use the same high-speed network with low latency times. For optimal performance, advanced fetching techniques like paging and data caching is used on various levels throughout the application.

File system

Codebeamer may use disk storage for non-transactional data or large files. An example is Document Management, where big files can be more efficiently stored/retrieved on the native file-system than in SQL databases.

SCM tools use their native format (a Git repository is stored on the filesystem), but their information is automatically synchronized with the SQL database by using the appropriate event hooks or change listeners (such as SCMLoop).

Another native disk storage is the [Lucene search engine](https://lucene.apache.org/)![](../../codebeamer/images/out_336.png), which uses its proprietary indexing technology to perform free-text searches more efficiently. Lucene indexes are automatically and periodically updated when changes happen in Codebeamer ALM. This process is controlled by the Event engine and other mechanisms throughout the system.

Performance Test Results

[Codebeamer](../../codebeamer/admin_guide/2760890.html#wwID0EJ3IDB "Codebeamer ALM's Official Scalability Performance Test Report 2019") [ALM's Official Scalability Performance Test Report 2019](../../codebeamer/admin_guide/2760890.html#wwID0EJ3IDB "Codebeamer ALM's Official Scalability Performance Test Report 2019")

Was this helpful?

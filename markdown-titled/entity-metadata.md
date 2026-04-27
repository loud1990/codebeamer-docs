# Entity Metadata

_Source HTML: 27385.html_

Entity Metadata

Overview

Entity metadata is a simple facility in Codebeamer to manage generic metadata in global scope or around Codebeamer entities, like projects, documents, issues, and such. Using metadata, you can create, update, delete and query textual key-value pairs.

Primary uses:

1. Global scope: storing custom data for the whole Codebeamer instance. For example, the root path of the Subversion instance running externally.

2. Entity scope: storing custom data for one entity. For example, Facebook URLs for your projects.

Configuring Metadata Types

To specify metadata types, uncomment and edit the \<metadata\> entities in the \$CODEBEAMER_HOME/tomcat/webapps/cb/WEB-INF/classes/general.xml configuration file. When you have finished, you will need to restart Codebeamer to pick up the changes.

The definitions are simple:

``` Preformatted

<metadata key="com.intland.sap.sapdokumentnummer" displayName="SAP Document Number" entityType="5" />
```

1. key: Must be a unique identifier. We recommend using [Fully Qualified Names](http://en.wikipedia.org/wiki/Fully_qualified_name)![](../../codebeamer/images/out_336.png) (FQN), similar to Internet addresses or fully qualified Java class names.

2. displayName: Primarily shown in the user interface.

3. entityType: Type of the entity you want this to apply.

User Interface

After you have configured some metadata types and restarted Codebeamer, new entries will appear in the Properties screen of documents, directories and wiki pages. (Currently, the user interface of this feature is limited only to these types.)

Programming

Learning the Internal API

Start reading the Javadoc from the EntityMetadataManager class.

Tip: Storing Structured Data

As the value component of the key-value pairs is a string, you can use the [CLOB](http://en.wikipedia.org/wiki/Character_large_object)![](../../codebeamer/images/out_336.png) pattern to serialize larger information to a string. For example, a simple, but powerful approach can be serializing your Java objects to XML with [Xstream](http://xstream.codehaus.org/)![](../../codebeamer/images/out_336.png).

Was this helpful?

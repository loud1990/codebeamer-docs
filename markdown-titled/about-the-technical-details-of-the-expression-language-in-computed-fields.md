# About the Technical Details of the Expression Language in Computed Fields

_Source HTML: dg_about_the_technical_details_of_the_expression_language_in_computed_fields.html_

About the Technical Details of the Expression Language in Computed Fields

The Codebeamer-specific Expression Language (EL) is built on [JBoss EL](https://docs.jboss.org/seam/2.0.2.SP1/reference/en-US/html/elenhancements.html), which enhances [JSP 2.0 EL](https://en.wikipedia.org/wiki/Unified_Expression_Language).

Features of [EL 2.1](https://en.wikipedia.org/wiki/Unified_Expression_Language) or any major versions are not supported.

For more information about the Unified Expression Language, see [Java EE 5 Tutorial](http://java.sun.com/javaee/5/docs/tutorial/doc/bnahq.html).

Implementation of the Codebeamer Expression Language

The Codebeamer-specific Expression Language is implemented in the com.intland.codebeamer.persistence.util.TrackerItemFilterEL Java class. This class provides the implementations for the following scenarios:

â€¢ The resolution of Codebeamer-specific context variables (explained on the page [Context Variables](../../codebeamer/user_guide/ug_context_variables.html#wwID0ERYWX "Context Variables")) through the inner FieldValueResolver Java class, which extends the [DefaultELResolver](https://docs.spring.io/spring-webflow/docs/current/api/org/springframework/binding/expression/el/DefaultELResolver.html) class

â€¢ Codebeamer-specific computed field functions

The com.intland.codebeamer.persistence.util.TrackerItemFilterEL Java class also supports the following actions:

â€¢ Creating an initial [ELContext](https://docs.spring.io/spring-webflow/docs/current/api/org/springframework/binding/expression/el/DefaultELContext.html) for a specific TrackerLayoutDto tracker and TrackerItemDto item

â€¢ Parsing, compiling, and validating expressions in a specific context

â€¢ Executing compiled expressions in a specific context

Usage of the Codebeamer Expression Language

The Codebeamer internal APIs use the expression language for the following functionalities:

â€¢ Tracker field configuration

â—¦ To compute the field value as the result of an expression

â—¦ To hide the field when the expression yields a true value

â—¦ To declare the field as mandatory when the expression yields a true value

â€¢ Configurations related to the fields to update

â—¦ To compute the new value of the field as the result of an expression. This includes the following features:

â–ª Mass edit

â–ª Workflow actions, such as Update item properties, Update referring items, Create new Upstream / Downstream referring items

â–ª State transition configuration to define the expression for a condition

â€¢ Specific tracker view types

â—¦ To convert TrackerItemFilterExpression into an appropriate TrackerItemFilterPredicate or TrackerItemUpdatePredicate

Example of a Custom Function

To see an example that extends the Expression Language with a custom function, refer to [Extending the Expression Language with Custom Functions](../../codebeamer/developers_guide/dg_extending_the_expression_language_with_custom_functions.html#wwID0EH2VFB "Extending the Expression Language with Custom Functions").

Was this helpful?

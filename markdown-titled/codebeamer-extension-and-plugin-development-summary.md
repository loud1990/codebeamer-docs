# Codebeamer Extension and Plugin Development Summary

_Source HTML: 784583.html_

Codebeamer Extension and Plugin Development Summary

Swagger Documented Rest based API

[Swagger V3](../../codebeamer/developers_guide/11631738.html#wwID0EG6WGB "Swagger V3") has been built for designing APIâ€™s with the OpenAPI Specification (OAS), and has continued to meet the needs of developers building APIs with OAS. Swagger validates our design in real-time, checks for OAS compliancy, and provides visual feedback on the go.

REST API (v1) documentation and examples

â€¢ The usage of the new [Swagger V3](../../codebeamer/developers_guide/11631738.html#wwID0EG6WGB "Swagger V3") API is strongly recommended for new development.

â€¢ [REST API (v1)](../../codebeamer/developers_guide/117612.html#wwID0EB2IEB "REST API (v1)") remains maintained, however, no further development is planned.

Wiki plugin development

The development of own Wiki plugins (E.g. own reports, charts, etc.), to extend Codebeamer with, is also possible. For the Wiki plugin API documentation and examples, see [Wiki API](../../codebeamer/developers_guide/566240.html#wwID0EZUOFB "Wiki API")

The Wiki plugin sources are built into Codebeamer, and the related java source files can also be found inside the Codebeamer package installed on your computer: YOUR DRIVE:\CB-XX.XX-SPX\tomcat\webapps\cb\codebeamer-wiki-plugins-src-XX.XX-SPX.zip

Most plugins use [Velocity](http://velocity.apache.org/)![](../../codebeamer/images/out_336.png) for HTML templating. The velocity templates for plugins can be found in the Codebeamer package installed on your computer: YOUR DRIVE:\CB-XX.XX-SPX\tomcat\webapps\cb\config\templates\wiki-plugin.

Jenkins Plugin and Jenkins Integration

Codebeamer's [Jenkins](http://jenkins-ci.org/)![](../../codebeamer/images/out_336.png) plugins allow communication and integration with Codebeamer servers. See [Jenkins Plugins](https://codebeamer.com/cb/project/1025) for details.

Word Templating (Customizing, Examples)

Custom Word templates can also be added to Codebeamer. For the process of creating Word templates, see: [Word Templates in CB 7.2 - 9.2](../../codebeamer/user_guide/ug_word_export_customization.html#wwID0E665AB "Word Templates in CB 7.2 - 9.2").

For detailed, custom Word template examples, see: [An example of customizing Word templates in round-trip export](../../codebeamer/user_guide/204342.html#wwID0EJCFBB "An Example of Customizing Word Templates in Round-Trip Export") and [Customizing export template for Test Management: exporting Test Runs](../../codebeamer/user_guide/489956.html#wwID0EJTFBB "Customizing Export Template for Test Management: Exporting Test Runs").

Was this helpful?

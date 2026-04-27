# Implementing the Plugin Class

_Source HTML: dg_implementing_the_plugin_class.html_

Implementing the Plugin Class

Here is the code of an example plugin that receives one optional parameter name (which defaults to "World"), and renders some welcome text based on this:

``` Preformatted
package com.intland.codebeamer.wiki.plugins;



import java.util.Map;



import com.ecyrd.jspwiki.WikiContext;

import com.intland.codebeamer.wiki.plugins.base.AbstractCodeBeamerWikiPlugin;



public class HelloWorldDemoPlugin extends AbstractCodeBeamerWikiPlugin {

  public String execute(WikiContext context, Map params) {

      String name = (String)params.get("name");

     if(name == null) {

            name = "World";

       }



       return "Hello " + name + "!";

 }
```

}

Implement the execute method that returns the String that will get rendered into the final HTML output. The argument [context](http://web.archive.org/web/20070710021539/https://www.ecyrd.com/~jalkanen/JSPWiki/javadoc/com/ecyrd/jspwiki/WikiContext.html) carries state information about the current wiki rendering process, while params is a named map of parameters that are passed from the markup.

For more information, see the [JSPWiki javadocs](https://jspwiki.apache.org/apidocs/2.12.1/) and the source code of various [JSPWiki plugins](https://jspwiki-wiki.apache.org/Wiki.jsp?page=JSPWikiPlugin).

Was this helpful?

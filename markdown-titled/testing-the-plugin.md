# Testing the Plugin

_Source HTML: dg_testing_the_plugin.html_

Testing the Plugin

Now, restart Codebeamer to reload the wiki plugins.

Add the following markup to a wiki testpage:

``` Preformatted
[{HelloWorldDemoPlugin}]



[{HelloWorldDemoPlugin name='Joe'}]
```

Alternatively, you can use the generic syntax with the fully qualified classname of your plugin class if your plugin is not in the cb.wiki.plugins package:

``` Preformatted
[{INSERT com.mycompany.MyPlugin WHERE param1=value1,param2=value2 }]
```

What you should see now is:

``` Preformatted
Hello World!


Hello Joe!
```

Was this helpful?

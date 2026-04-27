# External JavaScript Extensions

_Source HTML: 22229578.html_

External JavaScript Extensions

From Codebeamer 22.04, external JavaScript and CSS files can be used to extend Codebeamer functionality and customize the UI.

The following pages can be extended and customized with extensions:

â€¢ Tracker Views.

â€¢ Tracker Item Views.

â€¢ Reference selector.

â€¢ Reports.

[TABLE]

Using external scripts

The following should apply to custom script files before they can be loaded and used:

â€¢ Script files must be located in \<codebeamer Installation dir\>/repository/config/customization/js before starting Codebeamer. If Codebeamer is running, changes made to the folder or the script files are not processed until Codebeamer is restarted.

â€¢ Custom scripts must be wrapped in jQuery's load function.

â€¢ externalScripts must be enabled in Application Configuration.

Wrapping external scripts

In order for the DOM to be ready, external scripts have to be wrapped in jQuery's load function, in the following way:

``` Preformatted
$(window).on('load', function() {

  ...

  <external script>

  ...

});
```

Application Configuration

Loading external scripts to various Codebeamer pages can be enabled or disabled in System Admin \> Application Configuration menu, by adding the following section:

``` Preformatted
...

"externalScripts" : {

    "enabled" : true

}

...
```

The default value is false.

For more information about the Application Configuration, see: [Application configuration](../../codebeamer/install_guide/5848463.html#wwID0E2PXKB "Application Configuration").

Example

This example provides a step-by-step description of using scripts for customizing and extending Codebeamer functionality and UI, given that appropriate settings were applied in Application Configuration before. In this example, the page title of the Reports \> New Report page changes color to red and back to white when clicked.

1. Stop Codebeamer.

2. Download the following files:

â—¦ [script.js](https://codebeamer.com/cb/displayDocument/script.js?artifact_id=22229578&doc_id=22229580)

â—¦ [style.css](https://codebeamer.com/cb/displayDocument/style.css?artifact_id=22229578&doc_id=22229582)

3. Copy the files to \<codebeamer Installation dir\>/repository/config/customization/js, before starting Codebeamer.

4. Start Codebeamer.

5. Go to Reports \> New Report page.

6. Click the page title: 'New Report', it should change to red.

7. Click the title again, it should change back to white.

8. Console log should display the following message: external script - title clicked.

9. A message with the same text is also recorded in Codebeamer log.

Content of files

[script.js](https://codebeamer.com/cb/displayDocument/script.js?artifact_id=22229578&doc_id=22229580):

``` Preformatted
$(window).on('load', function() {



    const msg = "external script - title clicked";



    $( ".page-title" ).click(

      function() {

        $(this).toggleClass( "title-red" );

        console.log(msg);

        codebeamer.MessageLogger.error(msg);

      }

    );



});
```

[style.css](https://codebeamer.com/cb/displayDocument/style.css?artifact_id=22229578&doc_id=22229582):

``` Preformatted
.title-red {

    color: red !important;

}
```

Was this helpful?

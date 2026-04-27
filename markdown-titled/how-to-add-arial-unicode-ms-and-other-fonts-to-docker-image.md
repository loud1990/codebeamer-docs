# How to Add Arial Unicode MS and other Fonts to Docker Image

_Source HTML: 21709219.html_

How to Add Arial Unicode MS and other Fonts to Docker Image

Since Codebeamer 22.04 the default 'Arial Unicode MS' font was removed from the codebase.

To install Arial Unicode MS or any other font on the docker container:

1. Add volume with the font(s) to /home/appuser/.fonts folder to the container.

2. On startup the docker image will install all fonts in the folder, check /home/appuser/codebeamer/startup.log for the fc-cache command output.

3. Verify in the application logs that Arial Unicode MS font is loaded correctly (the application only checks for Arial Unicode MS font in MxGraphFontUtil module).

Was this helpful?

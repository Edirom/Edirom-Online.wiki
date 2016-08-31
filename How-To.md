Work in progress!

# Build Process
* **How can I debug Edirom Online?** Prior to building the app go to `[PathToYourEdirom-OnlineSourceDirectory]/index.html` and change l. 38 to `<script src="ext/ext-debug.js"></script>`. Then build and upload the app and use Firefox/Firebug to debug your code.

# Desktop
* **Where can I change the branding of my Edirom Online?** Go to `[PathToYourEdirom-OnlineSourceDirectory]/app/view/desktop/TopBar.js` and edit l. 71. Then go to `[PathToYourEdirom-OnlineSourceDirectory]/packages/eoTheme/sass/var/button/Button.scss` and edit l. 225.
* **How could the work switch and the search button be activated?** Go to `[PathToYourEdirom-OnlineSourceDirectory]/app/view/desktop/TopBar.js` and uncomment ls. 74–76. 

# Content Windows
* **Are the dimensions of content windows restricted?** When opened e.g. from the Navigator, window height is set to the max. desktop height, width is set to x% of the desktop's width. You can set the initial width of every content window by propagating it together with the calling link in the navigator in [edition].xml:
    
`<navigatorItem xml:id="navItem-1" sortNo="1  targets="xmldb:exist:///db/contents/PathToYourSourcesFolder/source.xml[width:500]">
    <names>
        <name>Score</name>
    </names>
</navigatorItem>`


# Annotations
linking to multiple measures in annotations
* are measures in a "row"? -> Edirom transforms to tstamp+xyz
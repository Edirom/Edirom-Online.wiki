Work in progress!
# Content Windows
* **Are the dimensions of content windows restricted?** No! When opened e.g. from the Navigator, window height is set to the max. desktop height, width is set to x% of the desktop's width. You can set the initial width of every content window by propagating it together with the calling link in the navigator in [edition].xml:
    
`<navigatorItem xml:id="navItem-1" sortNo="1  targets="xmldb:exist:///db/contents/[PathToYourSourcesFolder]/[source].xml[width:975]">
    <names>
        <name>Score</name>
    </names>
</navigatorItem>`
* **How could I configure content window dimensions globally?** Go to l. 

# Annotations
linking to multiple measures in annotations
* are measures in a "row"? -> Edirom transforms to tstamp+xyz
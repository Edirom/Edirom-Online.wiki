# Linking to XML resources in the eXist-database

These xmldb-uris are generally used by Edirom Online to open contents.

## Link to source

### opening default view
`xmldb:exist:///ABSOLUTE-PATH-TO-RESOURCE`

e.g.
`xmldb:exist:///db/contents/edition-12345678/sources/source1.xml`

### opening specified location in the source
`xmldb:exist:///ABSOLUTE-PATH-TO-RESOURCE#XML-ID`

e.g., a page
`xmldb:exist:///db/contents/edition-12345678/sources/source1.xml#edirom_surface_87c87e5d-37bc-463d-9f13-6d2940472db2`

e.g., a measure
`xmldb:exist:///db/apps/contents/musicSources/freidi-musicSource_A.xml#A_mov0_measure11`

If you want to specify multiple resource just concatenate their xmldb URIs with `;`:

```[xmldb-URI];[xmldb-URI]```

# Links from outside Edirom Online

## link to Edirom Online

Depending on the domain of your deployment, the server setup, and forwards. In a standard local server environment this might be:
`http://localhost:8080/exist/apps/EdiromOnline/`

## Link to Edirom Online setting the active edition

`http://localhost:8080/exist/apps/EdiromOnline?edition=[EDITION-ID]`

## Link to Edirom Online setting the active work

`http://localhost:8080/exist/apps/EdiromOnline?work=[WORK-ID]`

This will automatically also set the `activeEdition`.

## link to Edirom Online opening a specified window/object

In addition to the above 'link to Edirom Online' use the `uri` parameter to supply a xmldb-uri ([see above](#linking-to-xml-resources-in-the-exist-database)) to the database content that should be opened in Edirom Online, e.g.:

`http://localhost:8080/exist/apps/EdiromOnline/?uri=xmldb:exist:///db/apps/contents/audioSources/freidi-recording_Janowski1994.xml`

Edirom Online will open the objects in their respective default view and window size.

### link to Edirom Online opening multiple specified windows/objects

As the above and append additional resource-links separated by `;`, e.g.:

`http://localhost:8080/exist/apps/EdiromOnline/?uri=xmldb:exist:///db/apps/contents/audioSources/freidi-recording_Janowski1994.xml;xmldb:exist:///db/apps/contents/librettoSources/freidi-librettoSource_KA-tx4.xml`

# JS

The function handling links in Edirom Online is defined by the [de.edirom.online.controller.LinkController](https://github.com/Edirom/Edirom-Online/blob/c2aface10b08b3bbaa93353c9d92f4ec27d344b9/app/controller/LinkController.js) as follows:

`loadLink: function(uri, cfg){ ... }`

The two parameters given are:
* **uri** any uri may be entered; nevertheless there are mechanisms for relative or absolute links and some special cases for certain 'protocols' such as 'edirom:' or 'xmldb:exist' 
* **cfg** is an JS object containing various options for defining things such as opening a link in a new Edirom Online window or defining width of the openend window.

For more details please see the below examples.

## Examples

### open object window in default view with default parameters
`loadLink('xmldb:exist:///db/apps/contents/audioSources/freidi-recording_Janowski1994.xml',{});`

### open target element in its default view (e.g. open a specific measure of a music source in measureBasedView)
`loadLink('xmldb:exist:///db/apps/contents/musicSources/freidi-musicSource_A.xml#A_mov0_measure11',{});`

### open object window in default view with defined window width
`loadLink('xmldb:exist:///db/apps/contents/audioSources/freidi-recording_Janowski1994.xml',{width:'600px'});`

### To be translated
* Ein Fenster, in dem eine Ressource bereits angezeigt wird, aktualisieren. Falls die Ressource noch nicht geöffnet ist, wird ein neues Fenster geöffnet *
window.parent.loadLink('xmldb:exist:///db/apps/contents/musicSources/freidi-musicSource_A.xml#A_mov0_measure11', {useExisting:true});

* Ein Fenster, in dem eine Ressource bereits angezeigt wird, aktualisieren. Falls die Ressource nicht geöffnet ist, wird der Link ignoriert *
window.parent.loadLink('xmldb:exist:///db/apps/contents/musicSources/freidi-musicSource_A.xml#A_mov0_measure11', {onlyExisting:true});

* Öffnen mehrerer Ressourcen *
window.parent.loadLink('xmldb:exist:///db/apps/contents/audioSources/freidi-recording_Janowski1994.xml;xmldb:exist:///db/apps/contents/musicSources/freidi-musicSource_A.xml#A_mov0_measure11');

* Sortieren der mit diesem Aufruf zu öffnenden Fenster nach dem Öffnen der Ressourcen (im Moment geht nur ’sortGrid’, wenn ihr auch zeilen- oder reihenweise Sortierung braucht, lasst es mich kurz wissen) *
window.parent.loadLink('xmldb:exist:///db/apps/contents/audioSources/freidi-recording_Janowski1994.xml', {sort:’sortGrid'});

* Wenn zusätzlich noch bestehende Fenster (Array der Window-Objekte) mit sortiert werden sollen (wir nutzen das bei den Anmerkungen und dem „öffne alle“-Button, um die Anmerkung selbst mit zu sortieren) *
window.parent.loadLink('xmldb:exist:///db/apps/contents/audioSources/freidi-recording_Janowski1994.xml', {sort:’sortGrid’,sortIncludes:[win1,win2]});
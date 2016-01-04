# Links inside Edirom Online

## Link to source

### opening default view
`xmldb:exist:///ABSOLUTE-PATH-TO-RESOURCE`

e.g.
`xmldb:exist:///db/contents/edition-12345678/sources/source1.xml`

### opening specified page of source
`xmldb:exist:///ABSOLUTE-PATH-TO-RESOURCE#SURFACE-ID`

e.g.
`xmldb:exist:///db/contents/edition-12345678/sources/source1.xml#edirom_surface_87c87e5d-37bc-463d-9f13-6d2940472db2`

# Links from outside Edirom Online

## link to Edirom Online

Depending on the domain of your deployment, the server setup, and forwards. In a standard local server environment this might be:
`http://localhost:8080/exist/apps/EdiromOnline/`

## link to Edirom Online opening a specified window/object

In addition to the above 'link to Edirom Online' use the `uri` parameter to supply the location of the content to be displayed, e.g.:

`http://localhost:8080/exist/apps/EdiromOnline/?uri=xmldb:exist:///db/apps/contents/audioSources/freidi-recording_Janowski1994.xml`

# JS

## open object window in default view
`window.parent.loadLink('xmldb:exist:///db/apps/contents/audioSources/freidi-recording_Janowski1994.xml');`

* Ein neues Fenster in der Ansicht des Elements, das angefragt wurde (falls ihr spontan noch Element-Arten habt, die von diesem Mechanismus noch nicht unterstützt werden, sagt bitte kurz Bescheid) *
window.parent.loadLink('xmldb:exist:///db/apps/contents/musicSources/freidi-musicSource_A.xml#A_mov0_measure11');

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
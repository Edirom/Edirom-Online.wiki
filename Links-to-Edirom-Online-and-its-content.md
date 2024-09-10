# Linking to XML resources in the eXist-database

These xmldb-uris are generally used by Edirom Online to open contents.

## Link to source

### opening default view

```
xmldb:exist:///ABSOLUTE-PATH-TO-RESOURCE
```

e.g.

```
xmldb:exist:///db/contents/edition-12345678/sources/source1.xml
```

### opening specified location in the source

```
xmldb:exist:///ABSOLUTE-PATH-TO-RESOURCE#XML-ID
```

e.g., a page

```
xmldb:exist:///db/contents/edition-12345678/sources/source1.xml#edirom_surface_87c87e5d-37bc-463d-9f13-6d2940472db2
```

e.g., a measure

```
xmldb:exist:///db/apps/contents/musicSources/freidi-musicSource_A.xml#A_mov0_measure11
```

If you want to specify multiple resource just concatenate their xmldb URIs with `;`:

```
[xmldb-URI];[xmldb-URI]
```

# Links from outside Edirom Online

## link to Edirom Online

Depending on the domain of your deployment, the server setup, and forwards. In a standard local server environment this might be:

```
http://localhost:8080/exist/apps/EdiromOnline/
```

## Link to Edirom Online setting the active edition

```
http://localhost:8080/exist/apps/EdiromOnline?edition=[EDITION-ID]
```

## Link to Edirom Online setting the active work

```
http://localhost:8080/exist/apps/EdiromOnline?work=[WORK-ID]
```

This will automatically also set the `activeEdition`.

## link to Edirom Online opening a specified window/object

In addition to the above 'link to Edirom Online' use the `uri` parameter to supply a xmldb-uri ([see above](#linking-to-xml-resources-in-the-exist-database)) to the database content that should be opened in Edirom Online, e.g.:

```
http://localhost:8080/exist/apps/EdiromOnline/?uri=xmldb:exist:///db/apps/contents/audioSources/freidi-recording_Janowski1994.xml
```

Edirom Online will open the objects in their respective default view and window size.

### link to Edirom Online opening multiple specified windows/objects

As the above and append additional resource-links separated by `;`, e.g.:

```
http://localhost:8080/exist/apps/EdiromOnline/?uri=xmldb:exist:///db/apps/contents/audioSources/freidi-recording_Janowski1994.xml;xmldb:exist:///db/apps/contents/librettoSources/freidi-librettoSource_KA-tx4.xml
```

# JS

The function handling links in Edirom Online is defined by the [de.edirom.online.controller.LinkController](https://github.com/Edirom/Edirom-Online/blob/develop/app/controller/LinkController.js) as follows:

```js
loadLink: function(uri, cfg){ ... }
```

The two parameters given are:
* **uri** any uri may be entered; nevertheless there are mechanisms for relative or absolute links and some special cases for certain 'protocols' such as 'edirom:' or 'xmldb:exist' 
* **cfg** is an JS object containing various options for defining things such as opening a link in a new Edirom Online window or defining width of the openend window.

For more details please see the below examples.

## Examples

### open object window in default view with default parameters

```js
loadLink('xmldb:exist:///db/apps/contents/audioSources/freidi-recording_Janowski1994.xml',{});
```

### open target element in its default view (e.g. open a specific measure of a music source in measureBasedView)

```js
loadLink('xmldb:exist:///db/apps/contents/musicSources/freidi-musicSource_A.xml#A_mov0_measure11',{});
```

### open object window in default view with defined window width

```js
loadLink('xmldb:exist:///db/apps/contents/audioSources/freidi-recording_Janowski1994.xml',{width:'600px'});
```

### Update a window that’s already displaying a resource

1. If the resource is not open in any window a new window will be opened

  ```js
  window.parent.loadLink('xmldb:exist:///db/apps/contents/musicSources/freidi-musicSource_A.xml#A_mov0_measure11', {useExisting:true});
  ```

2. If the resource is not open in any window, ignore the link

  ```js
  window.parent.loadLink('xmldb:exist:///db/apps/contents/musicSources/freidi-musicSource_A.xml#A_mov0_measure11', {onlyExisting:true});
  ```

### Open multiple resources

```js
window.parent.loadLink('xmldb:exist:///db/apps/contents/audioSources/freidi-recording_Janowski1994.xml;xmldb:exist:///db/apps/contents/musicSources/freidi-musicSource_A.xml#A_mov0_measure11');
```

* Additionally sort the resources after they have been opened
  
  (At the moment this option only supports the `sortGrid` option)

  ```js
  window.parent.loadLink('xmldb:exist:///db/apps/contents/audioSources/freidi-recording_Janowski1994.xml', {sort:’sortGrid'});
  ```

* If at the same instance windows that are already opened (array of window-objects) should be included in the sort

  This is for example being used with the "open all" Button in annotation windows to include the annotation window in the sort

  ```js
  window.parent.loadLink('xmldb:exist:///db/apps/contents/audioSources/freidi-recording_Janowski1994.xml', {sort:’sortGrid’,sortIncludes:[win1,win2]});
```
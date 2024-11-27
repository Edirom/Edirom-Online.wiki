## Participants

Salome Obert, Niko Beer, Dennis Ried, Benjamin Bohl

## Agenda

* **zentrales MEI Modul**
  * get MEI version
* **Prefs** und zentrale Konfigurierbarkeit
  * bisherige 
    * `application_language`
    * `annotation_layout` (EdiromOnline.view.window.annotationLayouts.AnnotationLayout1 |…2 |…3 |…4)
    * `image_prefix` (xs:string /xs:URI)
    * `image_server` (digilib|leaflet|openseadragon)
    * `edition_path`
    * `additional_css_path` (xmlsb:uri, xmldb:exist:///db/apps/weber-klarinettenquintett-eol-emeritus/resources/css/main.css) ?Warum eigentlich mit xmldb: Präfix?
    * `concordance_navigator_open_on_start` (xs:string "true"/"false")
    * `start_documents_uri` (xmldb-uri, e.g. xmldb:exist:///db/apps/weber-klarinettenquintett-eol-emeritus/texts/text-1.xml)
  * Ideen 
    * Render TopBar ja oder nein
    * Render TaskBar ja oder nein
    * custom get navigator config: steht in Zusammenhang mit custom xpaths/xqueries für Titel etc. 
      * alternativ einfach JSON-Objekt-Übergabe
    * xpaths / xqueries für Quellentitel Siglen etc.
    * welche views an welchen Objekttypen
    * get-Link Target sollte komplett über prefs funktionieren 
      * was ist eine source was in werk, welche views dafür
      * ?unterschiedliche MEI-Versionen gleichzeitig?
  * Edirom-MEI-Schemata 
    * schematron?
    * Bezugspunkt mei_all?
    * Schema als Edirom-Online-Code-Dokumentation 
      * z.B. measure/@n. bzw @label 
        * @n zwingend?
        * @label optional + schematron dass dies das Anzeigelabel des Taktes ist

## Development

### Dokumentation

* Suchfenster: Index-Konfiguration

### releaes

* 1.0.0-Release für Ende des Jahres geplant (beta.6 nach wie vor für 1. Mai 2023 geplant)
  * [Issues](https://github.com/Edirom/Edirom-Online/milestone/25) für nächstes Release
  * dependency-Clean up
  * Sencha, openSeaDragon aufräumen --> LeafLet-Unterstützung klären
  * [Milestone](https://github.com/Edirom/Edirom-Online/milestone/14) ist demnächst zu prüfen

## Dates

nächstes Meeting: Mittwoch, 8.3.2023, 14 Uhr
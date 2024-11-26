## participants

Dennis Friedl, Kristin Herold (minutes), Benjamin Bohl, Niko Beer, Tobias Bachmann, Dennis Ried, Silke Reich, Daniel Jettka, Hizkiel Mitiku Alemayehu, Daniel Röwenstrunk

## Agenda

* **licensing**, continued discussion from developer meeting (13.–15.5.2024)
  * two ideas: stay with GPL in the old edirom, but use MIT license for new code vs stay with GPL also for new edirom
  * **_TODO_**: do more research about licenses and decide at a future community meeting, especially: if we put closed software into GPL, switch from GPL to MIT means we can not make a decision today
  * update after meeting (@bwbohl): bzgl. Lizenz der Edirom Online – [Sencha](https://www.sencha.com/legal/open-source-faq/) ist da sehr eindeutig.  Wenn man die GPL Version von ExtJS benutzt, dann muss man open source unter GPL veröffentlichen.

## Development

### Pull Requests

* PR _Feature: Auto measure label handling_ github [#302](https://github.com/Edirom/Edirom-Online/pull/302)
* PR _Fix for 281_ github [#380](https://github.com/Edirom/Edirom-Online/pull/380) --\> merged

### Issues

* upgrade of ExtJS [#375](https://github.com/Edirom/Edirom-Online/issues/375)
* all agree, leaflet is deprecated? [#117](https://github.com/Edirom/Edirom-Online/issues/117)
  * not leaflet itself is deprecated (only hoftheater used this) but we do not use it anymore --\> PR to delete anything with leaflet
* label-issue [#378](https://github.com/Edirom/Edirom-Online/issues/378) done
  * we want to close this one for now
  * delete the three view-labels
  * add type in front of bugfix
  * maybe delete high priority and use priority option from github
* Remove unused xql files [#366](https://github.com/Edirom/Edirom-Online/issues/366)
  * context? deprecate unused XQuery functions [#203](https://github.com/Edirom/Edirom-Online/issues/203)
* bug: TEI Facsimile SplitView is broken [#370](https://github.com/Edirom/Edirom-Online/issues/370)

## Dates

* next Edirom Community Meeting: 3.7.2024, 2pm CEST
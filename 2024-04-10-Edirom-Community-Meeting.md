@krHERO (minutes)

## Agenda

* **mailinglist** [edirom-l](https://lists.uni-paderborn.de/mailman/listinfo/edirom-l) is set up
* start to investigate **Edirom Development** [project](https://github.com/orgs/Edirom/projects/4) on github to improve our community work
  * TODO (developer-meeting 13.–15.5.2024): revise, update
* discussion: use of github **copilot**, input @daniel-jettka
  * impression: could make a lot of programming work faster
  * it seems to work quite good with code completion and also with auto complete suggestions
  * if you use it too extensive, there is the risk you do not understand the code anymore

## Project in focus: Zimmermann-Gesamtausgabe

* @bwbohl presents data model of [BAZ-GA](https://zimmermann-gesamtausgabe.de/)
* no use of category and priority for annotations
* flexible data model in sencha should be possible, taxonomies are of interest, could emphasize a more data-driven edirom

## Development

* **[audio player web component](https://github.com/Edirom/edirom-audio-player)** (@daniel-jettka)
  * in the concept phase
  * we have to develop on our own, no existent audio player meets our needs
  * feedback from the community: option to hide controls
* idea pitch (@bwbohl): REST:less Edirom **customisation**
  * XQuery and XSLT, CSS and JS injection, see also /add/data/xql/getText.xql
  * at the moment several informations in the (quite static) preference file 
    * BAZGA tries to find a place where the overwrites can live
  * general: think about what is the best way to do project-specific extensions/modifications, role of the core code, edirom reloaded project aims to work on modularization --\> collect use cases


## Dates

* next Edirom Community Meeting: 8.5.2024, 2pm CEST
* Edirom developer meeting: 13.–15.5.2024, Paderborn
## Participants

Tobias Bachmann, Niko Beer, Dennis Friedl, Daniel Jettka, Francesco Maccherini, Silke Reich, Daniel Röwenstrunk, Mark Saccomano, Peter Stadler, Christophe Weis

## Agenda

* **next release** IV/2025 should happen until end of this year, have a look to open issues in [text](https://github.com/orgs/Edirom/projects/4/views/23)

* **Web components**
  * repo for current [edirom web components](https://github.com/Edirom/edirom-web-components)
  * see also tei publisher: [web components](https://unpkg.com/@teipublisher/pb-components@1.0.0/dist/api.html), [github](https://github.com/eeditiones/tei-publisher-components/tree/master/src)
    * have a look at web components communication system with events
    * a whole package is loaded (in one repo)
  * besides current bigger web components we could also have small web components, eg for buttons, see [frontend:119](https://github.com/Edirom/Edirom-Online-Frontend/issues/119)
  * where in Edirom put configuration of web components?
  * where put info which wc to load
    * preference to have a package manager (npm)
    * take care of orchestration of web components, stable APIs are needed
    * use web components in the frontend in the build time
  * should they be submodules or in the EO code?
    * we want to have the big web components in their own repos, a repo for smaller components eg repo "core-components" could be interesting
  * what defines a web component, when should it be a js module rather than a web component?


## Development

* one [bug](https://github.com/Edirom/Edirom-Online-Frontend/issues/111) "Click event on annotation marker only works once" for next release still needs an assignee

### Milestones

* see issues for next release 
  * EO [v2.2.0](https://github.com/Edirom/Edirom-Online/milestone/31)
  * EO frontend [v1.2.0](https://github.com/Edirom/Edirom-Online-Frontend/milestone/6)
  * EO backend [v1.2.0](https://github.com/Edirom/Edirom-Online-Backend/milestone/3)

## Dates

* next edirom community meetings, 2pm 
  * 3.12.2025
  * 7.1.2026
  * 4.2.2026
  * 4.3.2026
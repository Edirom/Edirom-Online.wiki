## Participants

Mark Saccomano, Kristin Herold, Daniel Jettka, Daniel Röwenstrunk, Peter Stadler, Hizkiel Alemayehu, Dennis Friedl, Silke Reich, Tobias Bachmann

## Agenda

**separation of frontend and backend**
* we have 4 repos now PLUS single repos for the webcomponents
  * [Edirom-Online](https://github.com/Edirom/Edirom-Online) where the community meets and the development is planned, will contain docker-file to build the edirom-online [#550](https://github.com/Edirom/Edirom-Online/issues/550)
  * [Edirom-Online-Backend](https://github.com/Edirom/Edirom-Online-Backend) 
  * [Edirom-Online-Frontend](https://github.com/Edirom/Edirom-Online-Frontend)
  * [Edirom-Online-API](https://github.com/Edirom/Edirom-Online-API) will contain OpenAPI Swagger definition of API
* organizational
    * we want to place issues in the dedicated repos (backend, frontend and web components) and make sure to add the [Edirom Development](https://github.com/orgs/Edirom/projects/4/views/1) project to each issue, to be able to track them properly
    * the Edirom-Online repo is freezed for a short while, to take care about the update and movement of branches
    * PRs should be closed in Edirom-Online and can be opened again in the repos where the branches moved
    * backend and frontend repos can build their own .xar files and both can be added to the exist db along with a datapackage, also a docker-file will be developed in the Edirom-Online repo to build the whole software using frontend and backend repos; the documentation has to be updated alongside
  * the separation was done after v1.0.0, so no crucial development happened in the Edirom-Online repo after the release; PR affected only docs, that will stay in Edirom-Online anyway

**update sencha** 
* docker [PR554](https://github.com/Edirom/Edirom-Online/pull/554)

## Development

### Issues

* separation of frontend and backend [issue 536](https://github.com/Edirom/Edirom-Online/issues/536) 
  * todo: [update](https://github.com/Edirom/Edirom-Online/issues/536#issuecomment-2694811440) branches and move to dedicated repos
* two issues (hopefully) easy to solve --> postpone to next meeting
  * delete printButton [#549](https://github.com/Edirom/Edirom-Online/issues/549)
  * delete .java-version [#544](https://github.com/Edirom/Edirom-Online/issues/544)

### Pull requests

* Reactivate metadata view [PR423](https://github.com/Edirom/Edirom-Online/pull/423) --> postpone to next meeting

### Milestones

* suggestion: release every 3 month
* finish the separation of frontend and backend 
* upgrade extJS

## Dates

* because of conferences in the first half of 2025, community meetings at the second wednesday of the month at 2pm (regular first wednesday of the month again 2.7.2025)
  * 9.4.2025
  * 14.5.2025
  * 11.6.2025 
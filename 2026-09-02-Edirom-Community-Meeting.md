## Participants

Benjamin Bohl, Dennis Friedl, Silke Reich, Daniel Jettka, Tobias Bachmann, Francesco Maccarini, Hizkiel Alemayehu, Daniel Röwenstrunk, Peter Stadler, Kristin Herold

## Agenda
* next release III/2026
  * focus: reduction of dependencies, modernisation/cleanup
  * dates regarding next release (see also [release-issue](https://github.com/Edirom/Edirom-Online/issues/694))
    * date for PR feature requests: 07.09.2026
    * dates for test phase: 15.09.2026 - 25.09.2026
    * date for release: 28.09.2026
* concordances with measures with same label (see question in Edirom channel) --> PR [backend:214](https://github.com/Edirom/Edirom-Online-Backend/pull/214) seems to solve some of this problems (does not address the duplicated label)
  * general hint: identify measures via ID
  * n-attributes should be unique, use label-attributes to "name" the measure 
  * Hizkiel and DanielJ will investigate an old PR merge and changes from Klarinettenquintett, might be not around anymore with new web component
  * todo: create an issue

## Development

* Web Components
  * (planned) web components to integrate until next release: 3D web component, window-web-component, image-viewer-web-component, concordance navigator
* [Parent] Consolidation and Cleanup of deactivated features [issue:653](https://github.com/Edirom/Edirom-Online/issues/653) --> needs discussion in a bigger group, community will have a look if suggested decisions from reloaded team is agreed on, thanks for this :)


### Milestones

* see issues for next release 
  * EO [v2.5.0](https://github.com/Edirom/Edirom-Online/milestone/34)
  * EO frontend [v1.5.0](https://github.com/Edirom/Edirom-Online-Frontend/milestone/9)
  * EO backend [v1.5.0](https://github.com/Edirom/Edirom-Online-Backend/milestone/8)

### Issues and Pull Requests

* Pull Requests
  * Backend
    * [214](https://github.com/Edirom/Edirom-Online-Backend/pull/214) --> explained and discussed this one with the question from Agnes, DanielJ will do the review
  * Frontend
    * although already merged, please check if concordance navigator works properly for everyone https://github.com/Edirom/Edirom-Online-Frontend/pull/264 --> todo: take some edge cases to our test cases for the next release (edition example)

* Issues
  * ...

## Dates

* next edirom community meetings, 2pm 
  * 7.10.2026
  * 4.11.2026
  * 2.12.2026
  * 6.1.2027
  * 3.2.2027
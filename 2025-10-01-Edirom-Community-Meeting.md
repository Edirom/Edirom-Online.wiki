## Participants

Silke Reich, Dennis Friedl, Francesco Maccarini, Tobias Bachmann, Daniel Röwenstrunk, Benjamin W. Bohl, Mark Saccomano, Hizkiel Alemayehu, Daniel Jettka

## Agenda

* overview of [project edirom development](https://github.com/orgs/Edirom/projects/4)
  * plan content/focus of next release (IV/2025)
* strategy for future use of eXist-db?
  * talk to TEI-publisher people?
  * other projects too? MerMEId
* releases of [EO v2.1.0](https://github.com/orgs/Edirom/projects/4/views/23), [frontend v1.1.0](https://github.com/orgs/Edirom/projects/4/views/17), [backend v1.1.0](https://github.com/orgs/Edirom/projects/4/views/19)


## Development

* dynamic annotation classification (benni) [backend:issue83](https://github.com/Edirom/Edirom-Online-Backend/pull/83) [frontend:issue87](https://github.com/Edirom/Edirom-Online-Frontend/pull/87)
  * general need regarding feature development: add sample data to EditionExample
  * generic way to display project-specific classification models

* dynamic backend url
  * config.json to specify backend url and make it configurable

### Milestones

* integrate web components
  * where in Edirom put configuration of web components?
  * where put info which wc to load
  * should they be submodules or in the EO code?
  * what defines a web component, when should it be a js module rather than a web component?

## Dates

* next edirom community meetings, 2pm 
  * 5.11.2025
  * 3.12.2025
  * 7.1.2026
  * 4.2.2026
  * 4.3.2026
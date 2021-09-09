# ILRI *Live*stock *Gene*tics

LiveGene is an application for managing the projects, sampling activities, and their associated data, at ILRI.

The application is hosted with SymfonyCloud at:

https://livegene.ilri.org

There are 3 main parts:
- /#/ -> frontend application with data visualisations
- /api -> REST API for accessing the data programmatically
- /admin -> admin area for managing the data


***
## Entities

There are the following entities in the application:
* Project
* Organisation
* Partnership
* PartnershipType
* Contact
* StaffMember
* StaffRole
* Country
* CountryRole
* SDG
* SDGRole
* AnimalSpecies
* AnimalSpeciesRole
* SamplingActivity
* SamplingDocumentation
* SamplingDocumentType
* Expenditure

The following graphic visualises the relations between the entities.

![drawing](https://github.com/ilri/livegene/blob/master/docs/assets/drawing.png)
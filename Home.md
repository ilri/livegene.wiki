# ILRI *Live*stock *Gene*tics

LiveGene is an application for managing the projects, sampling activities, and their associated data, at ILRI.

The application is hosted with SymfonyCloud at:

https://livegene.ilri.org

***
## Application structure

There are 3 main parts:
- [/#/](https://livegene.ilri.org/#/) -> frontend application with data visualisations
- [/api](https://livegene.ilri.org/api) -> REST API for accessing the data programmatically
- [/admin](https://livegene.ilri.org/admin) -> admin area for managing the data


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

### Relationships

The **Project** is the central entity in the model. A _project_ has an _ILRI code_, a _short name_ and a _full name_. It is funded by a _donor_ (**Organisation**), has a _principal investigator_ (**StaffMember**) and _partnerships_ of different _partnership types_ with one or more _partners_ (**Organisation**). Beyond that there are other properties describing the _project_, as well further relationships to other entities.

Another important entity is **SamplingActivity**. It is central to all things revolving around the sampling management. Many **SamplingDocumentation** items can be linked to a **SamplingActivity**, which is related to **Project**, any number of **AnimalSpecies**, one or more **Organisation** and takes place in a **Country**.


[How to use the Admin?](https://github.com/ilri/livegene/wiki/How-to-use-the-Admin%3F)
## Introduction

Welcome to the PunkCore wiki. PunkCore is a Dublin Core Application Profile (DCAP) in progress for the description of the culture of Punk, including its music, its places, its fashion, its artistic expression through film and art, and its artifacts such as fliers, patches, buttons, and other ephemera. It's aim is to be simple and accessible for the casual user interested in documenting their Punk collection while also allowing for more granular description for the expert user.

The materials described by PunkCore potentially represent all formats, from traditional print publications to DIY zines, posters, fliers, photographs, sound recordings, video recordings, and three-dimensional objects. Because of the DIY nature of the Punk movement and general atmosphere of the music scene, many materials were not mass produced and could have unique format or preservation challenges which should be expressed in the metadata.

The user tasks PunkCore is designed to support are based on tasks outlined in Functional Requirements for Bibliographic Records (FRBR). These tasks are:
* Find – users should be able to discover Punk resources in local and/or aggregated databases and catalogs through searches based on attributes of Punk materials. These attributes could include: title, creator, contributor, date,
medium, and genre.
* Identify – users should be able to confirm that they have found the particular Punk resource they are seeking by differentiating it from similar resources. 
* Select – users should be able to select a resource that conforms to their needs based on language, format, content, etc. 
* Obtain – users should ultimately be able to use the metadata to access a resource, either via loan or purchase, or by visiting an archive or website. 

PunkCore is not intended to fully describe musical works. Ontologies have already been developed that richly capture musical works, recordings, and movements, and PunkCore should be regarded as an enrichment to these schemas in that it provides the contextual background for musical works associated with the Punk movement.

## Namespaces used, with prefixes

Dublin Core metadata terms (dc)  
<http://dublincore.org/documents/dcmi-terms/>

LODE: an ontology for Linking Open Descriptions of Events (lode)  
<http://linkedevents.org/ontology/>

MODS: Metadata Object Description Schema (mods)  
<http://www.loc.gov/mods/>

MARC relator terms (marcrel)  
<http://id.loc.gov/>

FOAF Vocabulary specification (foaf)  
<http://xmlns.com/foaf/spec/>

Music Ontology (mo)  
<http://purl.org/ontology/mo/>

## Domain model

![Domain model](https://drive.google.com/file/d/0BzdYUjgkcde_OFZQYUU3bmdyOHM/view?usp=sharing)

## Terms

### Resource

[Title](#title)  
[Alternative title](#alternative-title)  
[Date created](#date-created)  
[Date issued](#date-issued)  
[Date of copyright](#date-of-copyright)  
[Format](#format)  
[Size or duration](#size-or-duration)  
[Type](#type)  
[Language](#language)  
[Description](#description)  
[Contents](#contents)  
[Scene](#scene)  
[Identifier](#identifier)  
[Genre](#genre)  
[Subject](#subject)  
[Citations or references](#citations-or-references)  
[Source](#source)  
[Owner](#owner)  
[Rights](#rights)  

***

### Agent

[Group](#group)  
[Member](#member)  
[Person](#person)  
[Organization](#organization)  
[Name](#name)  
[Biographical or historical information](#biographical-or-historical-information)  
[Dates active](#dates-active)  
[Discography](#discography)  
[Bibliography](#bibliography)
***

### Event

[Event title](#event-title)  
[Event place](#event-place)  
[Event description](#event-description)  
[Event time](#event-time)  

***

### Resource

#### Title

|   |  |
|------|---|
| **Name of Term**        | dc:title                                  |
| **Term URI**            | http://purl.org/dc/terms/title             |
| **PunkCore Label**      | Title                                      |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | A name given to the resource.              |
| **PunkCore Definition** | --                                           |
| **Type of term**        | Element                                    |
| **Refines**             |                                            |
| **Refined by**          | Alternative title                          |
| **Obligation**          | Required                                   |
| **Occurrence**          | Not repeatable                             |  
<br />

#### Alternative title
|   | |
|------|---|
| **Name of Term**        | dc: title                                  |
| **Term URI**            | http://purl.org/dc/terms/alternative             |
| **PunkCore Label**      | Alternative title                                      |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | An alternative name for the resource.            |
| **PunkCore Definition** | --                                           |
| **Type of term**        | Element                                    |
| **Refines**             |    Title                                        |
| **Refined by**          |                           |
| **Obligation**          | Optional                                   |
| **Occurrence**          | Repeatable                             |
<br />

#### Date created
|   |  |
|------|---|
| **Name of Term**        | dc:created                                  |
| **Term URI**            | http://purl.org/dc/terms/created             |
| **PunkCore Label**      | Date created                                     |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | Date of creation of the resource.            |
| **PunkCore Definition** | --                                           |
| **Type of term**        | Element                                    |
| **Obligation**          | Required when applicable                                   |
| **Occurrence**          | Not repeatable                             |
<br />

#### Date issued
|   |  |
|------|---|
| **Name of Term**        | dc:issued                                  |
| **Term URI**            | http://purl.org/dc/terms/issued             |
| **PunkCore Label**      | Date issued                                     |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | Date of formal issuance (e.g., publication) of the resource.            |
| **PunkCore Definition** | --                                           |
| **Type of term**        | Element                                    |
| **Refines**             | Date created                                         |
| **Refined by**          |                           |
| **Obligation**          | Required when applicable                                   |
| **Occurrence**          | Repeatable                             |
<br />

#### Date of copyright
|   |  |
|------|---|
| **Name of Term**        | dc:dateCopyrighted                                  |
| **Term URI**            | http://purl.org/dc/terms/dateCopyrighted             |
| **PunkCore Label**      | Date of copyright                                     |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | Date of copyright.            |
| **PunkCore Definition** | --                                           |
| **Type of term**        | Element                                    |
| **Refines**             | Date created                                         |
| **Refined by**          |                           |
| **Obligation**          | Required when applicable                                   |
| **Occurrence**          | Repeatable                             |
<br />

#### Format
|   |  |
|------|---|
| **Name of Term**        | dc:format                                  |
| **Term URI**            | http://purl.org/dc/terms/format             |
| **PunkCore Label**      | Format                                     |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | The file format, physical medium, or dimensions of the resource.            |
| **PunkCore Definition** | --                                           |
| **Type of term**        | Element                                    |
| **Obligation**          | Optional                                   |
| **Occurrence**          | Repeatable                             |
<br />

#### Size or Duration
|   |  |
|------|---|
| **Name of Term**        | dc:extent                                 |
| **Term URI**            | http://purl.org/dc/terms/extent             |
| **PunkCore Label**      | Size or Duration                                     |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | The size or duration of the resource.          |
| **PunkCore Definition** | --                                           |
| **Type of term**        | Element                                    |
| **Obligation**          | Optional                                   |
| **Occurrence**          | Repeatable                             |
<br />

#### Type
|   |  |
|------|---|
| **Name of Term**        | dc:type                                 |
| **Term URI**            | http://purl.org/dc/terms/type             |
| **PunkCore Label**      | Type                                    |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | The nature or genre of the resource.         |
| **PunkCore Definition** | --                                           |
| **Source comments** | Recommended best practice is to use a controlled vocabulary such as the DCMI Type Vocabulary [DCMITYPE]. To describe the file format, physical medium, or dimensions of the resource, use the Format element.                                           |
| **Type of term**        | Element                                    |
| **Obligation**          | Optional                                   |
| **Occurrence**          | Repeatable                             |
<br />

#### Language
|   | |
|------|---|
| **Name of Term**        | dc:language                                 |
| **Term URI**            | http://purl.org/dc/terms/language             |
| **PunkCore Label**      | Language                                     |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | A language of the resource.          |
| **PunkCore Definition** | --                                           |
| **Source comments** | Recommended best practice is to use a controlled vocabulary such as RFC 4646 [RFC4646].                                           |
| **Type of term**        | Element                                    |
| **Obligation**          | Optional                                   |
| **Occurrence**          | Repeatable                             |
<br />

#### Description
|   |  |
|------|---|
| **Name of Term**        | dc:description                                 |
| **Term URI**            | http://purl.org/dc/terms/description             |
| **PunkCore Label**      | Description                                     |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | An account of the resource.          |
| **PunkCore Definition** | --                                           |
| **Refines** |                                            |
| **Refined by** | Contents                                           |
| **Type of term**        | Element                                    |
| **Obligation**          | Required                                   |
| **Occurrence**          | Repeatable                             |

#### Contents
|   | |
|------|---|
| **Name of Term**        | dc:tableOfContents                                 |
| **Term URI**            | http://purl.org/dc/terms/tableOfContents             |
| **PunkCore Label**      | Contents                                     |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | A list of subunits of the resource.          |
| **PunkCore Definition** | A list of subunits of the resource, including track listings, liner notes, or related accessories which will not be individually described.                                           |
| **Refines** | Description                                           |
| **Refined by** |                                            |
| **Type of term**        | Element                                    |
| **Obligation**          | Optional                                   |
| **Occurrence**          | Repeatable                             |
<br />

|   | **Publisher** |
|------|---|
| **Name of Term**        | dc:publisher                                 |
| **Term URI**            | http://purl.org/dc/terms/publisher             |
| **PunkCore Label**      | Publisher                                     |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | An entity responsible for making the resource available.         |
| **PunkCore Definition** | --                                          |
| **Type of term**        | Element                                    |
| **Obligation**          | Required when applicable                                   |
| **Occurrence**          | Repeatable                             |
<br />

#### Scene
|   |  |
|------|---|
| **Name of Term**        | dc:coverage                                 |
| **Term URI**            | http://purl.org/dc/terms/coverage             |
| **PunkCore Label**      | Scene                                     |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | The spatial or temporal topic of the resource, the spatial applicability of the resource, or the jurisdiction under which the resource is relevant.        |
| **PunkCore Definition** | A subculture designation based on a time, place, or style. Example: DC
Hardcore.                                     |
| **Type of term**        | Element                                    |
| **Obligation**          | Optional                                  |
| **Occurrence**          | Repeatable                             |
<br />

#### Identifier
|   |  |
|------|---|
| **Name of Term**        | dc:identifier                                 |
| **Term URI**            | http://purl.org/dc/terms/identifier             |
| **PunkCore Label**      | Identifier                                     |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | An unambiguous reference to the resource within a given context.        |
| **PunkCore Definition** | --                                     |
| **Type of term**        | Element                                    |
| **Obligation**          | Required if applicable                                  |
| **Occurrence**          | Repeatable                             |
<br />

#### Genre
|   | |
|------|---|
| **Name of Term**        | mods:genre                                 |
| **Term URI**            | http://www.loc.gov/mods/             |
| **PunkCore Label**      | Genre                                     |
| **Defined by**          | http://www.loc.gov/mods/ |
| **Source Definition**   | A term or terms that designate a category characterizing a particular style, form, or content, such as artistic, musical, literary composition, etc.        |
| **PunkCore Definition** | --                                     |
| **Source comments** | --                                     |
| **PunkCore comments** | Recommend use of PunkCore genre list as controlled vocabulary.                                  |
| **Type of term**        | Element                                    |
| **Obligation**          | Optional                                 |
| **Occurrence**          | Repeatable                             |
<br />

#### Subject
|   |  |
|------|---|
| **Name of Term**        | dc:subject                                 |
| **Term URI**            | http://purl.org/dc/terms/subject             |
| **PunkCore Label**      | Subject                                     |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | The topic of the resource.        |
| **PunkCore Definition** | --                                     |
| **Source comments** | Typically, the subject will be represented using keywords, key phrases, or classification codes. Recommended best practice is to use a controlled vocabulary.                                    |
| **PunkCore comments** | --                                  |
| **Type of term**        | Element                                    |
| **Obligation**          | Required                                 |
| **Occurrence**          | Repeatable                             |
<br />

#### Citations or references
|   |  |
|------|---|
| **Name of Term**        | dc:references                                 |
| **Term URI**            | http://purl.org/dc/terms/references             |
| **PunkCore Label**      | Citations or references                                     |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | A related resource that is referenced, cited, or otherwise pointed to by the described resource.        |
| **PunkCore Definition** | --                                     |
| **Type of term**        | Element                                    |
| **Obligation**          | Optional                                 |
| **Occurrence**          | Repeatable                             |
<br />

#### Source
|   |  |
|------|---|
| **Name of Term**        | dc:source                                |
| **Term URI**            | http://purl.org/dc/terms/source             |
| **PunkCore Label**      | Source                                   |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | A related resource from which the described resource is derived.        |
| **PunkCore Definition** | --                                     |
| **Source comments** | The described resource may be derived from the related resource in whole or in part. Recommended best practice is to identify the related resource by means of a string conforming to a formal identification system. |
| **PunkCore comments** | -- |
| **Type of term**        | Element                                    |
| **Obligation**          | Optional                                 |
| **Occurrence**          | Repeatable                             |
<br />

#### Owner
|   |  |
|------|---|
| **Name of Term**        | marcrel:owner                                 |
| **Term URI**            | http://id.loc.gov/vocabulary/relators/own             |
| **PunkCore Label**      | Owner                                     |
| **Defined by**          | http://id.loc.gov |
| **Source Definition**   | A person, family, or organization that currently owns an item or collection, i.e.has legal possession of a resource.        |
| **PunkCore Definition** | --                                     |
| **Type of term**        | Element                                    |
| **Obligation**          | Optional                                 |
| **Occurrence**          | Repeatable                             |
<br />

#### Rights
|   |  |
|------|---|
| **Name of Term**        | dc:rights                                 |
| **Term URI**            | http://purl.org/dc/terms/rights             |
| **PunkCore Label**      | Rights                                     |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | Information about rights held in and over the resource.       |
| **PunkCore Definition** | --                                     |
| **Source comments** | Typically, rights information includes a statement about various property rights associated with the resource, including intellectual property rights. |
| **PunkCore comments** | -- |
| **Type of term**        | Element                                    |
| **Obligation**          | Optional                                 |
| **Occurrence**          | Repeatable                             |
<br />

### Agent

#### Group
|   |  |
|------|---|
| **Name of Term**        | foaf:group                                |
| **Term URI**            | http://xmlns.com/foaf/spec/#term_Group             |
| **PunkCore Label**      | Group                                     |
| **Defined by**          | http://xmlns.com/foaf/spec/ |
| **Source Definition**   | A subclass of Agent       |
| **PunkCore Definition** | Used to describe a musical group, i.e. a band, or a collective of some other type such as a theater company, or artists’ collective.       |
| **Source comments** | The Group class represents a collection of individual agents (and may itself play the role of a Agent, i.e. something that can perform actions). While a Group has the characteristics of a Agent, it is also associated with a number of other Agents (typically people) who constitute the Group. While the formal description of membership criteria for a Group may be complex, the basic mechanism for saying that someone is in a Group is very simple. We simply use a member property of the Group to indicate the agents that are members of the group.  |
| **PunkCore comments** | -- |
| **Refines** | Agent |
| **Refined by** | Member |
| **Type of term**        | Sub-class           |
| **Obligation**          | Required when applicable                                 |
| **Occurrence**          | Repeatable                             |
<br />

#### Member
|   |  |
|------|---|
| **Name of Term**        | foaf:member                                 |
| **Term URI**            | http://xmlns.com/foaf/spec/#term_member             |
| **PunkCore Label**      | Member                                     |
| **Defined by**          | http://xmlns.com/foaf/spec/ |
| **Source Definition**   | Indicates a member of a group.       |
| **PunkCore Definition** | Used to refine members of a band or other group.       |
| **Type of term**        | Element                                    |
| **Obligation**          | Required when applicable                                 |
| **Occurrence**          | Repeatable                             |
<br />

#### Person
|   |  |
|------|---|
| **Name of Term**        | foaf:person   |
| **Term URI**            | http://xmlns.com/foaf/spec/#term_Person   |
| **PunkCore Label**      | Person  |
| **Defined by**          | http://xmlns.com/foaf/spec/ |
| **Source Definition**   | A person.       |
| **PunkCore Definition** | --       |
| **Source comments** | The Person class represents people. Something is a Person if it is a person. We don't nitpic about whether they're alive, dead, real, or imaginary. The Person class is a sub-class of the Agent class, since all people are considered 'agents' in FOAF. |
| **PunkCore comments** | --|
| **Type of term**  | Sub-class    |
| **Refines** | Agent |
| **Refined by** | Member |
| **Obligation**          | Required when applicable   |
| **Occurrence**          | Repeatable                 |
<br />

#### Organization
|   |  |
|------|---|
| **Name of Term**        | foaf:organization   |
| **Term URI**            | http://xmlns.com/foaf/spec/#term_Organization   |
| **PunkCore Label**      | Organization  |
| **Defined by**          | http://xmlns.com/foaf/spec/ |
| **Source Definition**   | An organization.       |
| **PunkCore Definition** | --       |
| **Source comments** | The Organization class represents a kind of Agent corresponding to social institutions such as companies, societies etc. |
| **PunkCore comments** | --|
| **Type of term** | Sub-class |
| **Refines** | Agent |
| **Refined by** |  |
| **Obligation**          | Required when applicable   |
| **Occurrence**          | Repeatable                 |
<br />

#### Name
|   |  |
|------|---|
| **Name of Term**        | foaf:name                                 |
| **Term URI**            | http://xmlns.com/foaf/spec/#term_member             |
| **PunkCore Label**      | Name                                     |
| **Defined by**          | http://xmlns.com/foaf/spec/ |
| **Source Definition**   | A name for some thing.       |
| **PunkCore Definition** | --       |
| **Source comments** | While foaf:name does not explicitly represent name substructure (family vs given etc.) it does provide a basic level of interoperability.     |
| **PunkCore comments** | --       |
| **Type of term**        | Element                                    |
| **Obligation**          | Required when applicable                                 |
| **Occurrence**          | Repeatable                             |
<br />

#### Biographical or historical information
|   |  |
|------|---|
| **Name of Term**        | dc:description                                 |
| **Term URI**            | http://purl.org/dc/terms/description             |
| **PunkCore Label**      | Biographical or historical information              |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | Description may include but is not limited to: an abstract, a table of contents, a graphical representation, or a free-text account of the resource.      |
| **PunkCore Definition** | Used to provide biographical or historical information about an agent.       |
| **Type of term**        | Element                   |
| **Obligation**          | Optional          |
| **Occurrence**          | Not repeatable       |
<br />

#### Dates active
|   |  |
|------|---|
| **Name of Term**        | dc:temporal                                 |
| **Term URI**            | http://purl.org/dc/terms/temporal            |
| **PunkCore Label**      | Dates active              |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | Temporal characteristics of the resource.      |
| **PunkCore Definition** | The period of time an agent was active.       |
| **Type of term**        | Element                   |
| **Obligation**          | Optional          |
| **Occurrence**          | Not repeatable       |
<br />

#### Discography
|   |  |
|------|---|
| **Name of Term**        | mo:discography                                 |
| **Term URI**            | http://purl.org/ontology/mo/discography            |
| **PunkCore Label**      | Discography              |
| **Defined by**          | http://purl.org/ontology/mo/ |
| **Source Definition**   | Used to link an artist to an online discography of their musical works. The discography should provide a summary of each released musical work of the artist.     |
| **PunkCore Definition** | --     |
| **Type of term**        | Element       |
| **Obligation**          | Optional          |
| **Occurrence**          | Repeatable       |
<br />

#### Bibliography
|   | |
|------|---|
| **Name of Term**        | dc:bibliographicCitation             |
| **Term URI**            | http://purl.org/dc/terms/bibliographicCitation          |
| **PunkCore Label**      | Bibliography              |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | A bibliographic reference for the resource.     |
| **PunkCore Definition** | Bibliography can be in the form of a list of resources, or a link to an external bibliography.   |
| **Type of term**        | Element       |
| **Obligation**          | Optional          |
| **Occurrence**          | Repeatable       |
<br />

### Event

#### Event title
|   |  |
|------|---|
| **Name of Term**        | dc:title             |
| **Term URI**            | http://purl.org/dc/terms/title          |
| **PunkCore Label**      | Event title              |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | A name given to the resource.     |
| **PunkCore Definition** | The name given to an event associated with a resource.   |
| **Type of term**        | Element       |
| **Obligation**          | Required when applicable        |
| **Occurrence**          | Not repeatable       |
<br />

#### Event place
|   |  |
|------|---|
| **Name of Term**        | lode:atPlace             |
| **Term URI**            | http://linkedevents.org/ontology/atPlace          |
| **PunkCore Label**      | Event place              |
| **Defined by**          | http://linkedevents.org/ontology/ |
| **Source Definition**   | [The value of this property is] a named or relatively specified place that is where an event happened.     |
| **PunkCore Definition** | The location at which an event took place.   |
| **Source comments** | This property relates an event to some meaningful place, which may have a name (e.g. "Paris") or may be defined relative to some other entity or entities (e.g. "the unincorporated area between Carson and Harbor Gateway"). An event may be related to more than one such place. |
| **PunkCore comments** | -- |
| **Type of term**        | Element       |
| **Obligation**          | Required when applicable        |
| **Occurrence**          | Repeatable       |
<br />

#### Event description
|   |  |
|------|---|
| **Name of Term**        | dc:description            |
| **Term URI**            | http://purl.org/dc/terms/description          |
| **PunkCore Label**      | Event description              |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | An account of the resource.    |
| **PunkCore Definition** | An account of an event.   |
| **Type of term**        | Element       |
| **Obligation**          | Required when applicable       |
| **Occurrence**          | Repeatable       |
<br />

#### Event time
|   |  |
|------|---|
| **Name of Term**        | lode:atTime            |
| **Term URI**            | http://linkedevents.org/ontology/atTime          |
| **PunkCore Label**      | Event time             |
| **Defined by**          | http://linkedevents.org/ontology/ |
| **Source Definition**   | [The value of this property is] an abstract instant or interval of time that is when an event happened.    |
| **PunkCore Definition** | An account of an event.   |
| **Source comments** | This property relates an event to some subjectively imposed temporal boundaries, i.e. a span of time. An event can be related to only one such span of time. |
| **PunkCore comments** | -- |
| **Type of term**        | Element       |
| **Obligation**          | Required when applicable       |
| **Occurrence**          | Not repeatable       |
<br />
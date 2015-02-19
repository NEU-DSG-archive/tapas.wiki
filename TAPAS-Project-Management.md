# Project Management 
## Work Plan
The work plans on this page give an overview of the TAPAS development work. 

More detailed work plans for specific areas:
* [Repository development]  
> _Detailed work plan for repository development_
* [User interface]
* [Schemas and stylesheets]  
 * ### Schemas 
    > _This is a more detailed work plan for the development of the TAPAS schema._

### Overall Goals  

1. Develop simple "no-abuse" schema that serves to define the minimum requirements TAPAS data must meet to achieve the bottom threshold of basic functionality:  

* test for presence of required data, e.g. in the TEI header  
* test to make sure there are no elements for which we have no processing model at all  
 
2. Develop a suite of "diagnostic" schemas to accompany specific stylesheets or display logic, to test whether individual files contain data necessary or appropriate for these processing situations  

3. Develop "target" user schema to guide/constrain the creation of new TAPAS data that would be processable in more high-function ways. Note that this schema is defining not a set of specific functions, but rather a rational data model that in turn can support a growing set of functions (without requiring constant updates to the data).   

4. With the user interface group, define the user configuration choices we want to be able to offer, and provide appropriate constraint to support them (i.e. to make sure that the appropriate data is present)  

5. Develop internal documentation for user schema and test schemas  

6. Develop public documentation and encoding guidelines for user schema

### Conceptual Tasks  

1. Based on profile of test data from contributors, decide where to draw the boundary between the data we consider to lie within the most basic TAPAS schema (i.e. data we can commit to supporting minimally in our "basic publishing" scenario, data that won't misbehave) and the data that we cannot support in this way. (Note that data outside this boundary could still be archived in the repository as long as it is TEI conformant, but we would not expect any meaningful publication behavior from it.)  

2. Define what happens in a "basic publishing" scenario, i.e. when we process a "low-level" (minimum requirements) TEI document: how much can we offer with this very basic and unconstrained/unpredictable data?  

3. Define the bottom edge of the higher range of functionality for the "advanced publishing" scenario, i.e. when we process a document that conforms to our "target" schema: what is the immediate set of more advanced options we could offer, that would be distinctly better than the "basic publishing" scenario?  

4. Understand how the schemas will influence the user work flow  

5. Understand/define what user-configurable options can be offered (in both the "basic" and "advanced" publishing flows) based on the data: for instance, which child of <choice> should be displayed.  


### Practical Tasks
* Work with a set of beta contributors who are willing to provide information about their data and feedback on schema constraint
* Build a set of test data; profile this data and get a sense of how disparate it is, where it is consistent and where the outlying exceptions are; decide where to draw the boundary
* Create "TAPAS tailored schema" based on what we think we can reasonably constrain, bearing in mind what we need to constrain in order to support effective publishing (at both the basic level and the higher-function level)  


***

* [Documentation and training]
* [Outreach, recruiting, and community development]
* [Project milestones]

### Immediate tasks
These tasks should be completed by the face-to-face (NEH-funded) meeting at Wheaton on December 5-7, 2012:
* Interface development for basic ingestion, management, and publication configuration: for review/testing at meeting
* Full draft data specification for review: metadata to be gathered from users on file upload, what file formats we will support (images, stylesheets, XML, etc.), what features we intend to support in TAPAS 1.0. For the face-to-face meeting, create document that expresses/details all of these points/decisions
* Draft documentation for test users for upload and publication process
* Recruit designer, ideally to attend face-to-face meeting

### Immediate followup tasks
These tasks follow immediately after the November meeting, completed by (roughly) end of January 2013:
* Final version of data specification
* Profile of test data, rough version of a basic publication stylesheet
* Public-grade documentation for test users

### By March 2013
These tasks should be completed by the face-to-face meeting tentatively planned for March 2013:

* Prototype in place for public testing
* Draft survey ready for review, to be sent to users; results of this survey guide grant proposal due in May 2013
* Complete draft of business model for review at meeting
* Refine schemas based on test data for review at meeting
* Ingestion of test data from project collaborators
* Refine interface to create a “best wireframe” level of design, ready for detailed engagement by graphic designer
* Develop publication stylesheets (functional level)
* Graphic design (Jeremy Boggs if possible; should attend the F2F)

### By end of project
We need to revisit and order/possibly expand this list after January 2013:
* Development of user documentation and tutorials
* Further user testing (semi-public?)
* Refinement of schemas
* Membership recruiting
* Finalize user interface
* Finalize documentation and tutorials

### Deferrable
These tasks are desirable but can be deferred if necessary:
* Transforms for advanced visualization, output of JSON, etc.
* API development: needs to be deferred pending more information about the Tuque API; our premises for the project architecture have changed. Now, the Drupal site is the main interface locus and data is pushed to the repository. API is a property of the Drupal site rather than of the repository. This is less about software development; we won’t be building a new API, but learning how to use the tools we have on hand to expose data. This is also deferrable in the sense that the service can function without it.
* Repository push function/preservation storage: this may not be necessary for the basic TAPAS services, and if we choose to wait/postpone offering long-term repository storage, this could be a second phase of the project

***
Previous work plan (for historical interest only)
**(NEH)**: NEH startup grant activities
**(IMLS)**: IMLS grant activities
**(UA)**: Unfunded activities

Oct-Dec 2011
* Hire Repository Developer
    
Jan-Mar 2012
*  (NEH)  January: NEH Meeting 1, wireframing
*   (IMLS) March: IMLS sprint
*   (IMLS) Metadata development

Apr-Jun 2012
* (NEH)   April: NEH Meeting 2, prototyping
*  (IMLS)  Metadata development
*  (IMLS)  API development
*  (IMLS)  Stylesheet development
*  (IMLS)  Initial planning of schemas 

Jul-Sep 2012
* (NEH)   July: NEH Meeting 3, Drupal plugins and modules for interaction with TAPAS API
*  (IMLS)  Stylesheet development
*  (IMLS)  Interface development for ingestion and management
*  (IMLS)  Documentation for test users
*  (IMLS)  Ingestion and profiling of test data from project collaborators
*  (IMLS)  Refine schemas based on test data

Oct-Dec 2012
* (NEH)   November: NEH Meeting 4, Drupal plugins and modules for TEI transformation
*  (IMLS)   Documentation for test users
*  (IMLS)   Ingestion of test data from project collaborators

Jan-Mar 2013
* (IMLS)   Review and refine ingestion and management interface
*  (IMLS)   Refine schemas and stylesheets based on test data

Apr-Jun 2013
* (IMLS)   User documentation and tutorials
*  (IMLS)   Interface development for display and publication

Jul-Sep 2013
* (IMLS)   User documentation and tutorials
*  (IMLS)   Interface development for display and publication, refinement of overall interface
*  (IMLS)   Business model and MOU draft

Oct-Dec 2013
* (IMLS)   Membership recruiting
*  (IMLS)   Finalize documentation and tutorials
*  (IMLS)   Finalize user interface 

***
**Annual Chart Summary**

AA: Andrew Ashton  

JF: Julia Flanders  

JM: Joe Mancino  

MP: Michael Park  

MS: Michael Spalti  

PM: Peter MacDonald  

PR: Patrick Rashleigh  

RA: Rafael Alvarado  

RD: Repository Developer  

SB: Syd Bauman  

SH: Scott Hamlin  

December 2011: Investigate Islandora...

![2012](https://sites.google.com/site/teipublishing/_/rsrc/1424320512152/work-plan/screenshot.png)

![2013](https://35418645-a-62cb3a1a-s-sites.googlegroups.com/site/teipublishing/work-plan/screenshot%202.png?attachauth=ANoY7coD_PwVO0Q9CXnTK8KWrKeSwKdEG2PgER13akyidHOnaqyUJvueYAKd95JF4-kFKXgKVie0xpv37YSfwosx31GRQ5gBWi0tiuaUE7qo1J-I5iXfKaUg9eSwzmycsTkyfAQvUbvHXq7ElDrlJp7skbauSk7ErAp1Kc4FFjw2_lm0-qVIBRU26osEBjz0I94vWRzWxij_AOja5IwCPqLv1ij5FRPIjGsUUjUMyOczJZvcACrLims%3D&attredirects=0)


 	 	 	 	 	 	 	          	          	          	 	 
 	 	 	 	 	 	 	 	 	 	 	 	 
 	 	 	 	 	 	 	 	 	 	 	 	 




## Meetings
## Project Documents
## People
## Outreach
## Problems and Bugs
## Grants 
## Tasks
## Calendar
## Project Updates
## Discussion Group
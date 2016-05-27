* Chair: Rosie (Nick)
* Notetaker: Jennifer

Per: [Schedule](https://docs.google.com/a/islandora.ca/document/d/1htjJ_HjZ9r8iv3oIGJ2vdAJwtd4-YAaIRoocvZhcIjM/edit#heading=h.yky9repqlqyb)

* Attending: Rosie, Melissa, Carell, Nick, Jordan, David, Donald, Brian, William, Bryan, Jennifer, Gabriela
  
* Apologies: Erik, Pat, Mark J., Mark B.

# Agenda

## Old Business

* [Previous meeting notes](https://github.com/Islandora/islandora/wiki/Roadmap-Meeting-May-13-2016-11:30-am-AST) 

* Islandora 7.x-1.7 Release
All blockers are now fixed and pull requests are merged. The second release candidate should be out today and a likely release date is Friday, June 3, 2016.

* LSAP [Islandora Awesome](https://groups.google.com/d/msg/islandora/1NhGZFocBbQ/B0viZoNNNQAJ)
     * Result: Islandora Awesome has been moved to Islandora Labs at [Islandora Awesome](https://github.com/Islandora-Labs/islandora_awesome). Melissa will write about the move of Islandora Awesome to Labs in the coming week.

## Interest Group Updates

* **Documentation IG** (Melissa): This IG met on Tuesday and here's the [Agenda](https://github.com/islandora-interest-groups/Islandora-Documentation-Interest-Group/blob/master/meetings/2016/Meeting-Notes-2016-05-24.md). The IG has come up with a template for Islandora documentation for the next release. There are also tips and instructions for committers. The IG is looking at recruitment and find more ways to reach out to the community. 

* **Dev Ops** (Mark Jordan): No report at this time. 

* **Metadata IG** (Jennifer): No report at this time.

* **IR interest group** (Bryan): [Notes](https://github.com/islandora-interest-groups/Islandora-IR-Interest-Group/blob/master/meetings/2016-05-26.md). Florida Virtual Campus will be trying to fill out some of the gaps for other universities in Florida for institutional repositories. They talked about standardizing the feature set for CLAW to ensure CLAW is ready for institutional repositories. 
 
## CLAW

* [Islandora & Drupal 8 Prospectus](https://docs.google.com/document/d/1kHxqt4mpQ_VkfBxty9V__aURnpNTQb1SjahLFyYwNVU/edit#)
  * Ready for discussion/approval: This was sent around in the Google+ area and am looking for review and thoughts to proceed on approval at the next meeting. Comments can be added to the document. 
* May sprint updates
  * [Sprint Milestone](https://github.com/Islandora-CLAW/CLAW/milestones/Community%20Sprint%20-%2007): We're coming on the last day of the sprint which was very productive. The restructuring is complete and individual projects are in their own repositories. Microservices have been broken out as well. The Drupal module has been broken out into its own repository. When we have our 1st release candidate, Drupal can be asked to promote this as a project. People have asked for an [introductory document](https://github.com/Islandora-CLAW/CLAW/blob/master/docs/user-documentation/intro-to-claw.md). You can also view this document on [CLAW](https://github.com/Islandora-CLAW/CLAW/issues/261) and the [community design](https://github.com/Islandora-CLAW/CLAW/blob/master/docs/user-documentation/intro-to-claw.md#community-driven-design)
  * [Intro doc for Islandora CLAW](https://github.com/Islandora-CLAW/CLAW/blob/master/docs/user-documentation/intro-to-claw.md)
    * [GitHub issue](https://github.com/Islandora-CLAW/CLAW/issues/261)
* CLAW Lessons update: The final lesson has been completed. All lessons have been [recorded](http://islandora.ca/CLAW). 
* CLAW Calls: Anyone is welcome to the Wednesday monthly call.
  * [May 18](https://github.com/Islandora-CLAW/CLAW/wiki/May-18%2C-2016): We had Justin Simpson the tech lead for Archivematica to talk about the format registry which uses machine-readable language for formats. This is now an API that returns Jason. The next step is to create an ontology. Nick will be a guest at the Archivematica camp in August. 
  * [May 25](https://github.com/Islandora-CLAW/CLAW/wiki/May-25%2C-2016): This concerned updates on sprints and Drupal planning talk on moving forward to Drupal 8. The move to Drupal 8 is a recurring topic.
* Cross community discussion
  * [API-X](https://wiki.duraspace.org/display/FF/2016-05-26+Fedora+API+Extensions+Meeting) (May 26): Every other week the API-X group meets. There is overlap with the architecture of CLAW and APIs. They discuss where these overlaps occurs such as where to [engage CLAW](https://github.com/fcrepo4-labs/fcrepo-api-x/issues/18). This is a funded effort now. 
  * [Performance/Scaling](https://wiki.duraspace.org/display/FF/2016-05-16+Performance+-+Scale+Meeting) (May 16): There are questions about how Fedora 4 can scale and perform on large scales. There are currently [4 tests](https://github.com/fcrepo4-labs/fcrepo4-jmeter#running-specific-performance-tests). Reporting is now being done and you can see the [1st report](https://wiki.duraspace.org/display/FF/2016-05+Performance+and+Scalability+Report). 
    * [JMeter tests](https://github.com/fcrepo4-labs/fcrepo4-jmeter#running-specific-performance-tests)
    * [May 2016 Report](https://wiki.duraspace.org/display/FF/2016-05+Performance+and+Scalability+Report)
  * [Format Policy Registry](https://github.com/Islandora-CLAW/CLAW/wiki/May-18%2C-2016) (May 18)
  * [PCDM 2.0](https://github.com/duraspace/pcdm/issues/53): This is a cross section between Islandora and Hydra which is thinking of data modeling. This is talking about file sets and how you model that. There will be a [workshop at OR](https://www.conftool.com/or2016/index.php?page=browseSessions&form_session=96). This workshop has a [vagrant machine](https://github.com/ruebot/pcdm-workshop-vagrant). This vagrant machine runs Islandora and Hydra.
  * Fedora Tech meetings: Every Thursday, 11am EST. Modeshape5 is a big part of the discussions. 
    * [May 19](https://wiki.duraspace.org/display/FF/2016-05-19+-+Fedora+Tech+Meeting)
    * [May 26](https://wiki.duraspace.org/display/FF/2016-05-26+-+Fedora+Tech+Meeting)
* [Project Plan](https://docs.google.com/document/d/1mHHVV2_nlmc7L6tNyX4T1wFO0MN49OJsqMGRzdEyt9k/edit#): We are always looking for feedback and comments. This is for the community and needs the community to comment. 

## Islandora Camps
 
* iCampBC2: There are about 10 seats left. The schedule has been [published](http://islandora.ca/camps/bc2016/schedule). There's a good mix of regional and other attendees. Rosie will be a development instructor. 

* iCampMO: No updates.

* Islandoracon: No updates.

 
## Round Table
* Brian H.: No updates.
* Bryan B.: No updates.
* Carell: No updates.
* David W.: Plans are firming up for the next Fedora camp which is at Columbia University in November. The METRO NY Libraries will be involved with that camp. 
* Gabriela: No updates. 
* Donald: Scholar is still being readied. Indexing [Sherpa Romeo](http://data.researchspaces.ca/romeo-view) and looking into the possibilities of pulling the full text and providing snapshots of changes in time. OR will conflict with the June 10th meeting. 
* Jennifer: No updates.
* Jordan: No updates.
* Melissa: Will be at the [Atlantic conference](https://apla2016.wordpress.com/) to talk about Islandora next week. An [Islandora workshop](http://accessconference.ca/) has been accepted for the Access 2016 conference. 
* Nick: They are hiring! The [position](http://jobs.code4lib.org/job/26009/) integrates work in both Islandora and Fedora.
* William: No updates.

## Next meeting: June 10
* Chair: Mark B
* Notes: Rosie

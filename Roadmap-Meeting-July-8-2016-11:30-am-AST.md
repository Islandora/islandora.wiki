* Chair: Melissa Anez
* Notetaker: David Wilcox

Per: [Schedule](https://docs.google.com/a/islandora.ca/document/d/1htjJ_HjZ9r8iv3oIGJ2vdAJwtd4-YAaIRoocvZhcIjM/edit#heading=h.yky9repqlqyb)

* Attending:  Melissa Anez, Brian Harrington, Carell Jackimiek, David Wilcox, Donald Moses, Kirsta Stapelfeldt, Mark Jordan, Mark Baggett, Noah Smith, Rosie Le Faive, Nick Ruest, William Panting
  
* Apologies:  Eric Koester, Gabriela M, Jordan Fields

# Agenda

## Old Business

* [Previous meeting notes](https://github.com/Islandora/islandora/wiki/Roadmap-Meeting-June-24-2016-11:30-am-AST) 

## New Business

* Proposal for notes; stop taking them in-line
* Islandora Release - Debrief of release managers, discussion of process.
  - [Auditor documentation](https://docs.google.com/document/d/1v01K-f3PFaNS_6DySKr8xw6gVWhmK-DuFv7Aa1sHlqw/edit)
* Islandora AGM - Coming up July 21st. Items for agenda?
* islandora.ca clean-up:
    * [Bibliography](http://islandora.ca/resources/bibliography)
    * [Ambassadors](http://islandora.ca/resources/people)

## Interest Group Updates

* **Documentation IG** (Melissa): 
* **Dev Ops** (Mark Jordan): 
* **Metadata IG** (Jennifer):
* **IR interest group** (Mark): 
* **Security Interest Group** (Rosie): 
   
## CLAW

* June sprint - Led by Jared Whiklo
  * [Sprint Milestone](https://github.com/Islandora-CLAW/CLAW/milestones/Community%20Sprint%20-%2008)  
* July sprint
  * [Sign-up](https://docs.google.com/spreadsheets/d/1hVeyoiSNNBk8RvtUAZxYQ57QURx89JFFzNey0yOUzcg/edit#gid=545802863)
  * [Sprint Milestone](https://github.com/Islandora-CLAW/CLAW/milestones/Community%20Sprint%20-%2009)
* CLAW Calls: Anyone is welcome to the Wednesday monthly call.
  * [June 29](https://github.com/Islandora-CLAW/CLAW/wiki/June-29%2C-2016)
  * [July 6](https://github.com/Islandora-CLAW/CLAW/wiki/July-06%2C-2016)
* Cross community discussion
  * API-X
    * [June 23](https://wiki.duraspace.org/display/FF/2016-06-23+Fedora+API+Extensions+Meeting) 
    * [July 7](https://wiki.duraspace.org/display/FF/2016-07-07+Fedora+API+Extensions+Meeting)
  * [Performance/Scaling](https://wiki.duraspace.org/display/FF/2016-06-24+Performance+-+Scale+Meeting) (June 24)
    * [JMeter tests](https://github.com/fcrepo4-labs/fcrepo4-jmeter#running-specific-performance-tests)
    * [Test 5](https://github.com/fcrepo4-labs/fcrepo4-jmeter/pull/8)
    * Next meeting, July 18, 11AM EST
  * [PCDM 2.0](https://github.com/duraspace/pcdm/issues/53)
  * Fedora Tech meetings: Every Thursday, 11am EST. 
    * [June 30](https://wiki.duraspace.org/display/FF/2016-06-30+-+Fedora+Tech+Meeting)
    * [July 7](https://wiki.duraspace.org/display/FF/2016-07-07+-+Fedora+Tech+Meeting)
  * [Hylandora](https://github.com/hylandora)
    * Docker sustainability
* [Project Plan](https://docs.google.com/document/d/1mHHVV2_nlmc7L6tNyX4T1wFO0MN49OJsqMGRzdEyt9k/edit#)
* [Drupalize.me](https://drupalize.me/)

## Islandora Camps
 
* iCampBC2: 
* iCampMO:  
* Islandoracon: 
 
## Round Table

## Next meeting: July 22 
* Chair: David
* Notes: Nick
* (Melissa will be absent; someone else will have to start the call)

# Minutes

## Old Business
* No comments

## New Business

### Proposal for notes; stop taking them in-line
* Motion approved

### Islandora Release - Debrief of release managers, discussion of process.
* [Auditor documentation](https://docs.google.com/document/d/1v01K-f3PFaNS_6DySKr8xw6gVWhmK-DuFv7Aa1sHlqw/edit)
  * Will move to the wiki
* Dan: During the process of 7.x-1.7 took a lot of notes
  * Useful steps for release process - generic workflow, things that need to happen at certain steps
  * What to do with the notes?
  * Dan will put the notes in the wiki
* How to improve the release process?
  * Document roles
    * Release Manager/Component Manager/Tester/Documenter/Auditor/Communications Manager
  * Improve and document timeline expectations
    * Call for release manager, volunteers, etc.
  * Nick: We are the stewards of this project and community
    * Need to create an open and welcoming environment for new contributors
    * http://islandora.ca/resources/contributors
    * Communication gets buy-in and volunteers, but it is difficult
    * In the past we had a release mailing list but no one signed up, so we moved to the official mailing list
      * Good because the process is transparent and open
    * Devoted time at Islandora Camps to go through the release process so we can learn and make things better
    * Last release (7.x-1.6) everything was announced on the mailing list,
      * Communication problems between members of discoverygarden and other community members
      * Some dgi employees were component managers but did not join the mailing list, making communication difficult
      * Example: https://github.com/Islandora/islandora_xml_forms/pull/207
        * This was a blocker issue for the release
        * Diego Pino reported it, and documented it.
        * Will and Jordan created a pull request and quickly merged it
        * The creator of the blocker issue was unable to review or test it, Diego Pino
        * The component manager was not even given time to review or test it, Diego Pino
        * discoverygarden employees completely stopped talking to the release manager (Nick) for the final two weeks of the release
      * Nick will not participate in any 7.x-1.x development due to the communications breakdown
    * Rift in the community is bad for the project
    * We should adopt core values similar to DPLA: https://dp.la/info/2016/07/05/dpla-tech-team-core-values/
    * Mark Jordan: This has come up with the Board of Directors, which John Eden is a part of
      * This needs to be a top-down effort.
      * Roadmap should recommend that this should be brought up at the Board meeting. An item on the agenda should be added to discuss the relationship between dgi and the Islandora Foundation with the aim of repairing the damage in the community
    * Nick: The committers need to step and take responsibility for managing releases
      * Tech lead should not be solely responsible for releases. Similar to Fedora, a call for release managers should go out
    * Donald: We need to bring in as many new people as possible, bring them up to speed with documentation, spread out the load amongst community members
    * Mark Jordan: The more new people we bring in, the more important communication and documentation becomes
      * An Assistant Release Manager should help organize all the communication, documentation, etc.
    * Nick: Committers should be mentors as well - it is listed in the committers' responsibilities.
      * Fedora typically has co-release managers to held spread the load
    * Melissa: Formal proposal: new roles for Release teams: Testing Manager, Documentation Manager, Auditing Manager, to steward and act as mentor for each of those roles.
      * Mark Jordan: Do we also need a Communications Manager? Could be the responsibility of the Release Manager
    * Donald: Many associations have a president, vice president, and past president. Helps ensure continuity and support
    
### Islandora AGM - Coming up July 21st. Items for agenda?
* https://docs.google.com/document/d/1oTxijl9olftVv_6KDBf0uXNj5b5noQZrU3I-karxErg/edit#
* The meeting will take place via Skype following Islandora Camp BC. 
* Jane: Have there been many new members this past year? Do we need an agenda item to report on the Board of Directors and Roadmap committee?
  * Melissa added an item for this

### islandora.ca clean-up:
  * [Bibliography](http://islandora.ca/resources/bibliography)
    * Has been around for a long time but difficult to keep up to date
    * Mark Jordan: The list lends some credibility to the project
    * Should be a community sourced list rather than something statically maintained
    * Donald: We should use the Islandora Scholar module to maintain an active list
    * Melissa: We do not currently have Islandora running on islandora.ca
    * Melissa: Will take this to Islandora Labs and invite contributions
      * Once it has been updated we can examine putting sample citations into sandbox and VM
  * [Ambassadors](http://islandora.ca/resources/people)
    * Seems like a good idea but hasn't seen much use
    * Mark Jordan: Has this been described in detail anywhere else?
    * Melissa: community@islandora.ca is the first point of contact for many new people
      * Can forward these people to appropriate contact as required
      * If we want to keep this page we need to refresh it
    * General support for removing this page. No support for keeping it
    * Action: Melissa will remove
  * Should we keep these pages around? If so how do we update and improve them? Or do we let them go?

### Interest Group Updates

#### Documentation IG (Melissa)
* https://github.com/islandora-interest-groups/Islandora-Documentation-Interest-Group/blob/master/meetings/2016/Meeting-Notes-2016-06-28.md
* Peter Murray shared docs on content models
* Talked about release docs
* Looking for representative to attend CLAW calls to keep on top of CLAW docs

#### Dev Ops (Mark Jordan)
* Meeting next Wednesday
* Clinton Graham from University of Pittsburgh wants to generate derivatives pre-ingest for performance reasons
  * He will join on the Wednesday call to explore this option

#### Metadata IG (Jennifer)
* Have not met since last Roadmap meeting

#### IR interest group (Mark)
* Have not met since last Roadmap meeting

#### Security Interest Group (Rosie) 
* https://github.com/islandora-interest-groups/Islandora-Security-Interest-Group/blob/master/meetings/2016-07-06.md
* Will present a draft of terms of reference for group and response team

### CLAW
* June sprint - Led by Jared Whiklo
  * [Sprint Milestone](https://github.com/Islandora-CLAW/CLAW/milestones/Community%20Sprint%20-%2008)  
  * Finished last week
  * Working around sustainability and spreading knowledge about the project
* July sprint
  * [Sign-up](https://docs.google.com/spreadsheets/d/1hVeyoiSNNBk8RvtUAZxYQ57QURx89JFFzNey0yOUzcg/edit#gid=545802863)
  * [Sprint Milestone](https://github.com/Islandora-CLAW/CLAW/milestones/Community%20Sprint%20-%2009)
  * Using ZenHub: zenhub.io
* CLAW Calls: Anyone is welcome to the Wednesday weekly call.
  * [June 29](https://github.com/Islandora-CLAW/CLAW/wiki/June-29%2C-2016)
    * Moving forward with Docker
    * OSGi, API-X work may overlap with the PDX work
    * Sprint planning
  * [July 6](https://github.com/Islandora-CLAW/CLAW/wiki/July-06%2C-2016)
    * PCDM 2.0, interoperability
      * Some division between the way Hydra and Islandora implements PCDM
* Cross community discussion
  * API-X
    * [June 23](https://wiki.duraspace.org/display/FF/2016-06-23+Fedora+API+Extensions+Meeting) 
    * [July 7](https://wiki.duraspace.org/display/FF/2016-07-07+Fedora+API+Extensions+Meeting)
  * [Performance/Scaling](https://wiki.duraspace.org/display/FF/2016-06-24+Performance+-+Scale+Meeting) (June 24)
    * [JMeter tests](https://github.com/fcrepo4-labs/fcrepo4-jmeter#running-specific-performance-tests)
    * [Test 5](https://github.com/fcrepo4-labs/fcrepo4-jmeter/pull/8)
    * Next meeting, July 18, 11AM EST
  * [PCDM 2.0](https://github.com/duraspace/pcdm/issues/53)
  * Fedora Tech meetings: Every Thursday, 11am EST. 
    * [June 30](https://wiki.duraspace.org/display/FF/2016-06-30+-+Fedora+Tech+Meeting)
    * [July 7](https://wiki.duraspace.org/display/FF/2016-07-07+-+Fedora+Tech+Meeting)
  * [Hylandora](https://github.com/hylandora)
    * Docker sustainability
* [Project Plan](https://docs.google.com/document/d/1mHHVV2_nlmc7L6tNyX4T1wFO0MN49OJsqMGRzdEyt9k/edit#)
  * Looking for input
* [Drupalize.me](https://drupalize.me/)
  * Anonymous donor gave us 5 accounts for this site
  * Accounts have been assigned to interested CLAW contributors
  * Using a spreadsheet to coordinate watching content

### Islandora Camps
 
#### iCampBC2
* Sold out, waiting list
* 2/3 regional attendees, others from all over

#### iCampMO
* Registration is open
* 4-5 registrants so far

#### Islandoracon
* Will reconvene planning committee after AGM

### Round Table
* Brian: Nothing to report
* Carell: Interested in Mark's report on DevOps and generating derivatives before ingest
  * Jared has been experimenting with this
  * Ingesting and generating derivatives can be very slow
* David: Nothing to report
* Donald: Did a soft launch of http://islandscholar.ca
  * UPEI uses https://github.com/roblib/php_listeners to generate derivatives
    * Turned a 2 year project into 3 months
    * Uses Taverna, Fedora, PHP-based
* Jordan: Nothing to report
* Mark B: Nothing to report
* Mark Jordan: Struggling with Solr. Not staying up.
  * Users are complaining they can't find anything
  * Have run Solr for 5-6 years without issues. Running Ubuntu in a RedHat environment has been a challenge
* Nick: Developer position got reposted
* Rosie: Dabbling in Drupal 8. Steep learning curve
* Will: dgi uses https://github.com/discoverygarden/islandora_job for derivative generation

Next Meeting: David will chair and Nick will take notes.
* Chair: Rosie Le Faive
* Notes: Melissa Anez

Per: [Schedule](https://docs.google.com/a/islandora.ca/document/d/1htjJ_HjZ9r8iv3oIGJ2vdAJwtd4-YAaIRoocvZhcIjM/edit#heading=h.yky9repqlqyb)

* Attending: 

# Agenda

## Old Business

* [Previous meeting notes](https://github.com/Islandora/islandora/wiki/Roadmap-Meeting-October-13th-2017-11:30-am-AST) 
* Islandora 7.x-1.10

## New Business  

* Welcome new member: Aaron Choate, University of Texas at Austin
* New [LSAP](https://islandora.ca/developers/lsap) - [Islandora Usage Stats Callbacks](https://groups.google.com/d/msg/islandora/RTfuveOg-hg/OgFRfkmoAQAJ)
* [TAG](https://github.com/Islandora/islandora/wiki/Islandora-Technical-Advisory-Group-Terms-of-Reference) has met
  * Collecting metrics on islandora instances
* Islandora Org chart
   * [Complex](https://drive.google.com/file/d/0B6EMDAWm-p57VnhxVmdmaFNVd3M/view?usp=sharing)
* Islandora Board of Directors meeting November 27th - anything to report or pass up the chain?


## Interest Group Updates

* **Documentation IG** (Melissa)
 * **Dev Ops** (Gavin)
* **Metadata IG** (Rosie)
* **IR interest group** (Bryan)
* **Security Interest Group** (Rosie)
* **Oral Histories Interest Group** (Kim)
* **UI Interest Group** (Rosie?)
   
## CLAW

## Islandora Camps

## Round Table

## Next meeting November 10th
* Chair: Melissa Anez
* Notes: David Wilcox


## Minutes

* Islandora 7.x-1.10
    * Coming up on the release date (Oct 31). No blockers, but Travis is misbehaving and does not play nice with PHP 5.3.3 right now. It's being fixed on the Travis end, hopefully soon. We're merging if things pass all other checks. Spreadsheet is still pretty red so we're hoping for a rush this weekend.

    

## New Business  

* New [LSAP](https://islandora.ca/developers/lsap) - [Islandora Usage Stats Callbacks](https://groups.google.com/d/msg/islandora/RTfuveOg-hg/OgFRfkmoAQAJ)
    * Everyone who contributed has a CLA
    * Licence is GPLv3
    * Drupal coding standards are in question
       * Mark Jordan will check coding standards and report back to Brandon and Bryan to get it fixed up. Will likely vote next meeting.
    * We should be more clear about how we test whether something adheres to Drupal coding standards. We have two pages relating to this in the wiki: [Coding Standards](https://github.com/Islandora/islandora/wiki/Coding-Standards) and [Installing Codesniffer](https://github.com/Islandora/islandora/wiki/Installing-and-configuring-codesniffer), but they need updating.
   * Melissa suggests we edit the LSAP to say:
      * “Adheres to Drupal Coding Standards, as indicated by passing Drupal Coder (https://www.drupal.org/project/coder) tests."
   * Jon suggests we make Travis the bar, even in Labs, to keep things consistent. Wording: "If the submission is a drupal module it must have travis enabled and testing coding standards as is done in the islandora core module."
   * Bryan suggest ensuring that coder review is enabled in the vagrant to make things easier for testing.
   * Coding standards and codesniffer links need refreshing badly. Melissa will add an item to upcoming Committers Calls to review small chunks of the documents each week so we get them updated.
* [TAG](https://github.com/Islandora/islandora/wiki/Islandora-Technical-Advisory-Group-Terms-of-Reference) has met  
* Islandora Org chart
   * [Complex](https://drive.google.com/file/d/0B6EMDAWm-p57VnhxVmdmaFNVd3M/view?usp=sharing)
   * since this has been around so long as a topic, Melissa will take it to email for one last round of comments and push for a vote next meeting if there have been no objections.
* Islandora Board of Directors meeting November 27th - anything to report or pass up the chain?
   * Question about whether we can gather better stats for Islandora installs


## Interest Group Updates

* **Documentation IG** (Melissa)
 * **Dev Ops** (Gavin)
* **Metadata IG** (Rosie)
* **IR interest group** (Bryan)
   * [notes](https://github.com/islandora-interest-groups/Islandora-IR-Interest-Group/blob/master/meetings/2017-10-26.md). Next meeting moving to accommodate American Thanksgiving.
* **Security Interest Group** (Rosie)
* **Oral Histories Interest Group** (Kim)
    * Had our last meeting earlier this month where we talked about CLAW. There was a lot of technical discussion involving modelling Oral Histories, and how you might discover and utilize transcripts. Our series of meetings have ended, and we are going to put out a call for topics for next year. The number of topics we get will determine how many future meetings we will have. It was a fun and productive 5 months. After this meeting you can take out Oral Histories as part of the rotating list in the meeting agendas.
* **UI Interest Group** (Rosie?)
   
## CLAW

* Next [sprint](https://docs.google.com/spreadsheets/d/1s5GCs9zrJsXevOulyRehpC-wdn4ShOVvEeaHDN_A2eo) is coming up. New participant from Serbia, looking to help add CentOS support. Lots of tickets incoming. Looking to push things into Views so it can be themed at will.

## Islandora Camps
  * Hoping to have a confirmed location for our 2018 European camp soon.

## Round Table

* Aaron: Launched [Archive of the Indigenous Languages of Latin America (AILLA)](https://www.ailla.utexas.org/) Team is building an internal DAMS with old codebase, with an eye to moving to CLAW soon
* David: Islandora Community and Collections panel at DLF went great. Overfilled the room.
* Danny: Knee-deep in core Drupal 8 functionality. 
* Jon: Pushed a bunch of PRs to let Islandora use IIIF viewer instead of Djatoka.

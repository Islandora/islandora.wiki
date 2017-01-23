* Chair: Kim Pham
* Notes: Rosie Le Faive

Per: [Schedule](https://docs.google.com/a/islandora.ca/document/d/1htjJ_HjZ9r8iv3oIGJ2vdAJwtd4-YAaIRoocvZhcIjM/edit#heading=h.yky9repqlqyb)

* Attending: Bryan Brown, Melissa Anez, Danny Lamb, Kim Pham, Carell Jackimiek, David Wilcox, Diego Pino, Jennifer Eustis, Jonathan Green, Nick Ruest, Will Panting, Rosie Le Faive, Kirsta Stapelfeldt
	
* Apologies: Jordan Fields, Donald Moses

# Agenda

## Old Business

* [Previous meeting notes](https://github.com/Islandora/islandora/wiki/Roadmap-Meeting-January-6th-2017-11:30-am-AST) 

## New Business  

* Bryan Brown stepping in for Jean Phillips
* When to unpin the [security notice](https://groups.google.com/d/msg/islandora/tBmPJeGKfD8/6h4VxlXQLwAJ)?
* New LSAP modules:
   * Islandora Badges
      * [Post](https://groups.google.com/d/msg/islandora/mJMkDZlHGRI/fInDAggdAQAJ)
      * [GitHub](https://github.com/bondjimbond/islandora_badges)
   * Islandora Social Metatags
      * [Post](https://groups.google.com/d/msg/islandora/oqivqI4f5Zs/K5lsxAcdAQAJ)
      * [GitHub](https://github.com/bondjimbond/islandora_social_metatags)
* Islandora 7.x-1.9 release

## Interest Group Updates

* **Documentation IG** (Melissa)
* **Dev Ops** (Gavin)
* **Metadata IG** (Jennifer)
* **IR interest group** (Mark)
* **Security Interest Group** (Rosie)
   
## CLAW

## Islandora Camps
 
* Islandoracon
  

## Round Table

## Next meeting: Feb 3rd
* Chair: Melissa Anez (subbing for Rosie Le Faive)
* Notes: Mark Baggett

# Minutes
## Attendance
* Bryan Brown
* Melissa Anez
* Danny Lamb
* Kim Pham (chair)
* Carell Jackimiek
* David Wilcox
* Diego Pino
* Jennifer Eustis
* Jonathan Green
* Nick Ruest
* Will Panting
* Rosie Le Faive
* Kirsta Stapelfeldt

## New Business

* Bryan Brown is stepping in for Jean Phillips for the foreseeable future (welcome to Roadmap!)
* The [security notice](https://groups.google.com/forum/#!topic/islandora/tBmPJeGKfD8) should be updated asap to reflect that this has been fixed and in what versions, then immediately unpinned. While this type of communication was said to fall under the purview of the Security Interest Group, the Group will not be meeting for several weeks and so Danny Lamb will draft the update to the notice, and post it on behalf of the Foundation.
* New LSAP modules:
   * Islandora Badges
      * [Post](https://groups.google.com/d/msg/islandora/mJMkDZlHGRI/fInDAggdAQAJ)
      * Result: Cannot proceed until harmonized with Altmetrics, which it is based off of, and which is also in Labs. Discussion should happen on the Committers call.
   * Islandora Social Metatags
      * [Post](https://groups.google.com/d/msg/islandora/oqivqI4f5Zs/K5lsxAcdAQAJ)
      * Result: a vote was taken to bring the module into Labs. The follow-up will be done by e-mail.
* LSAP procedure (arising): Rosie will draft the LSAP document into more of a checklist that can be followed, as the Roadmap committee found the existing document difficult to navigate while evaluating the above proposals, to be discussed next meeting.

## Interest Group Updates

Metadata
* Met on Jan 9th. [Notes](https://github.com/islandora-interest-groups/Islandora-Metadata-Interest-Group/blob/master/Meetings/01_9_2017.md)
* Summary: Working on MODS to RDF with help from Amherst team. Working on creating CLAW issues from existing Metadata Interest Group issues. Will work with Hydra to piggyback on their MODS to RDF work. 

IR
* Too few people for a proper meeting, see [update](https://github.com/islandora-interest-groups/Islandora-IR-Interest-Group/blob/master/meetings/2016-12-22.md).
* Don Richards is new Co-convener.
* Documenting all bugs in Islandora Scholar to squash a bunch before the release of 1.9.

## Claw Update

* Kim Pham's work on RDF UI has become a bunch of tickets in [CLAW](https://github.com/Islandora-CLAW/CLAW/issues).
* API-x has reached a milestone in that they have a [demo](https://github.com/fcrepo4-labs/fcrepo-api-x-demo) out. It's in Docker, so easy to install.
* Fedora 4.7.1 is coming out on Monday (barring apocalypse)
* API Specifications updated to deal with [Fixity](https://github.com/fcrepo/fcrepo-specification/pull/15) after the call about Fixity and consensus was reached and it has moved forward thanks to Ben Armintor, Adam Soroka, Nick Ruest. Also updated to clarify that [messaging can be synchronous or asynchronous](https://github.com/fcrepo/fcrepo-specification/pull/16). 
* There will be a (airquotes)"Release Candidate" of the API Specification; current working unofficial draft is [here](http://fcrepo.github.io/fcrepo-specification/). 
* Import/Export Sprint 3 [Stakeholder Feedback](https://wiki.duraspace.org/display/FF/Sprint+3+Stakeholder+Feedback) is open - please provide feedback! It's open until Jan 31.

## Islandora Conference

* Call for proposals closed and reviewing is in progress. Announcements will be made and a schedule set in early Feb.
* Early bird rate applies until Jan 31. If you submitted a proposal, and you find out you don't get in, you will still be able to get the early bird rate.

## Round Table

Brian
* Solution pack for Genetic Editions in the works, to be done by the end of March. Maybe [note-taker's note: hopefully!] will be discussed at Islandora Con

Carell
* Adding content - about 100,000 pages of the Winnipeg Tribune to be ingested! 400 local histories are already ingested.

David:
* A Fedora Camp in the UK is being planned, hopefully for April. A stateside event will be planned for later this year. Keep an eye out for announcements! 
* And doubled down on Nick's request to us to please give feedback for the [import/export sprint](https://wiki.duraspace.org/display/FF/Sprint+3+Stakeholder+Feedback) and [API-x](https://github.com/fcrepo4-labs/fcrepo-api-x-demo).  Noted that id.loc.gov is down today.

Diego:
* forming a local Islandora User's Group. First meeting will be in early Feburary.
* Drafting a solution pack that used to be called "postcard" but is now a broader, "correspondence" solution pack.
* Working with a partner with large storage needs (50TB), is working on a mod on top of Tuque that will write datastreams to different storage locations (such as Amazon S3 cloud storage) based on rules like datastream size. Not yet public. Will be more of a workflow than a pull request.

 

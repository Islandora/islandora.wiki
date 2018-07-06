* Chair: Danny Lamb
* Notes: Melissa Anez (for David Wilcox)

Per: [Schedule](https://docs.google.com/a/islandora.ca/document/d/1htjJ_HjZ9r8iv3oIGJ2vdAJwtd4-YAaIRoocvZhcIjM/edit#heading=h.yky9repqlqyb)

* Attending: Danny Lamb, Melissa Anez, Rosie Le Faive, Will Panting, Wei Xuan, Jon Green, Mark Jordan, Wilhelmina Randtke, Gavin Morris

# Agenda

## Old Business

* [Previous meeting notes](https://github.com/Islandora/islandora/wiki/Coordinating-Meeting-June-22nd-2018-11:30-am-AST) 

## New Business  

* Islandoracon 2019 Planning Committee
* [Draft](https://docs.google.com/document/d/1cFBPFkWsvdJN7p4vAzkZ4D_tq65I9Z7czZE8TXXWWsU/) Strategic Goals 2018/2019
* Upcoming Islandora Foundation AGM - report needed ([here's](https://docs.google.com/document/d/15Jb0J1L0Bosn5CbFM_7gMOJNI_LD1AiXtlkYz-qHet0/edit) last year's)
* New LSAP: [Islandora Dev 101](https://github.com/mjordan/islandora_dev101)
   * [listserv post](https://groups.google.com/d/msg/islandora/92gIR3_94WA/kavZdlmUBAAJ)

## Interest Group Updates

* **Documentation IG** (hiatus?)
 * **Dev Ops** (hiatus)
* **Metadata IG** (Rosie)
* **IR interest group** (Bryan)
* **Security Interest Group** (Rosie)
   
## CLAW

## Islandora Camps

* iCampEU
* iCampHRM
* 3rd 2018 camp?

## Round Table

## Next meeting July 20
* Chair: David Wilcox
* Notes: Anna St. Onge

# Minutes

* Welcome to new member Wei Xuan (taking over for Carell from University of Manitoba)

## Old Business

* [Previous meeting notes](https://github.com/Islandora/islandora/wiki/Coordinating-Meeting-June-22nd-2018-11:30-am-AST) 

   * Further note that Diego's release announcement was epic.

## New Business  

* Islandoracon 2019 Planning Committee
   * Melissa will put out a call for volunteers by email. Looking for members of the CC to sign up to help organize our third conference
   * Still need more bids for a location. Will put a deadline on the EOI call to see if that helps.
* [Draft](https://docs.google.com/document/d/1cFBPFkWsvdJN7p4vAzkZ4D_tq65I9Z7czZE8TXXWWsU/) Strategic Goals 2018/2019
   * Open for comments for two weeks, then it will go to the broader community for more comment. Goal is to have it ready by the AGM so that members can vote to make it official
* Upcoming Islandora Foundation AGM - report needed ([here's](https://docs.google.com/document/d/15Jb0J1L0Bosn5CbFM_7gMOJNI_LD1AiXtlkYz-qHet0/edit) last year's)
   * Looking for volunteers to draft a report
* New LSAP: [Islandora Dev 101](https://github.com/mjordan/islandora_dev101)
   * [listserv post](https://groups.google.com/d/msg/islandora/92gIR3_94WA/kavZdlmUBAAJ)
   * Suggested by iCampEU instructors, since it has been forked over and over
   * GPL licence was added once code crept in that touches Drupal, to meet Drupal standards
   * Melissa notes that the LSAP procedure for Labs expects a Drupal module, so a couple of the requirements don't fit for this (and some other contributions): Readme template and Drupal coding standards. We've made exceptions before (Islandora Awesome and Bibliography). Another exception is propose, and documented here. 
     * There is a readme on a module within the repo, and it follows our standard.
   * Melissa will follow the meeting to ask for votes from absentees.

## Interest Group Updates

* **Documentation IG** (hiatus?)
   * Put off until a rep is at the meeting
 * **Dev Ops** (hiatus)
* **Metadata IG** (Rosie)
   * Not on hiataus, but meeting was missed
* **IR interest group** (Bryan)
   * Has switched to Zoom. Discussion of LASIR at last meeting.
* **Security Interest Group** (Rosie)
   
## CLAW

* Big stuff happening. Support for CentOS has been merged in. Installer with work to produce Ubuntu and/or CentOS VM using Ansible. Working now to put it on bare metal. Smithsonian is doing some work on this to help promote use internally.
* [Sprint](https://islandora.ca/content/7x-claw-migration-sprint-call-volunteers) coming up in August. Focus is migration.
   * End goal is to take a basic 7.x image and migrate it into CLAW. Must handle MODS. It will get MODS into the system, and from there we'll need a more concrete tool to work through the MODS>RDF mapping. The Metadata Interest Group will be looped in through the whole process to keep things on track. So far the efforts of both groups are well in line.
   * Individual committers have already done some work on this, such as Jared Whikloj's [7.x to CLAW](https://github.com/whikloj/migrate_7x_claw) module.
* Danny hopes to demo using remote storage at iCampHRM. Drupal is multi-file-system aware at this point.
   * Uses [Flysystem](https://www.drupal.org/project/flysystem) and other components 
   * Further improvements coming once the Fedora community implements gets there

## Islandora Camps

* iCampEU
  * Budget in the black. Great experience, a lot of interest in CLAW 
* iCampHRM
  * Higher than typical number of comped registrations (members using benefits), so budget is a little in the red. Still a good group, great schedule of sessions.
* 3rd 2018 camp?
  * Possible west coast camp in the works

## Round Table

* Mark: SFU is working hard on migration from their IR to Islandora Scholar. 
* Rosie: Back from Ireland, heading to HRM as an attendee. Joining the CLAW sprint and working with the MIG. Looking to do a walkthrough of CLAW to help draw in new people, and evaluate how easy it is to deploy. 
* Wilhelmina: FLVC consortium is moving towards more training and support for smaller institutions and less IT work. They have 40 institutions, around 20 use Islandora is some way.


* Chair: Mark Jordan
* Notes: Gavin Morris

Per: [Schedule](https://docs.google.com/a/islandora.ca/document/d/1htjJ_HjZ9r8iv3oIGJ2vdAJwtd4-YAaIRoocvZhcIjM/edit#heading=h.yky9repqlqyb)

* Attending: 

# Agenda

## Old Business

* [Previous meeting notes](https://github.com/Islandora/islandora/wiki/Roadmap-Meeting-June-23rd-2017-11:30-am-AST) 
* Islandora AGM - review [report](https://docs.google.com/document/d/15Jb0J1L0Bosn5CbFM_7gMOJNI_LD1AiXtlkYz-qHet0/edit?usp=sharing)

## New Business  

* Put a licence on our [CoC](https://islandora.ca/codeofconduct)

## Interest Group Updates

* **Documentation IG** (Melissa)
 * **Dev Ops** (Gavin)
* **Metadata IG** (Jennifer)
* **IR interest group** (Bryan)
* **Security Interest Group** (Rosie)
* **Oral Histories Interest Group** (Kim)
* **UI Interest Group** (Rosie?)
   
## CLAW

## Islandora Camps
 
* OR2017

## Round Table

## Next meeting: 
* Chair: Gavin Morris
* Notes: Bryan Brown

# Minutes

## Old Business

* [Previous meeting notes](https://github.com/Islandora/islandora/wiki/Roadmap-Meeting-June-23rd-2017-11:30-am-AST)
* Islandora AGM - review [report](https://docs.google.com/document/d/15Jb0J1L0Bosn5CbFM_7gMOJNI_LD1AiXtlkYz-qHet0/edit?usp=sharing)
  * Using similar format to last time.
  * Thanks to Carol and Diego for putting in their hard work.
  * Please review as the intention is to send out by end of day Monday
  * Anonymous can comment

## New Business  

* Put a license on our [CoC](https://islandora.ca/codeofconduct)
  * Due to a few different communities (Hydra, DuraSpace etc.) using or incorporating wording from the Islandora CoC, the need for an official and open license has arisen.
  * While the Django license uses attribution, there was a question of being "viral" from raised by Mark Jordan.
  * Group voted 9 yeses to 1 abstain / neutral to use https://creativecommons.org/licenses/by/3.0/ as the official Islandora license.

## Interest Group Updates

* **Documentation IG** (Melissa)
 * Group is on hiatus.  


* **Dev Ops** (Gavin)
 * Group has not met yet. Next week.  


* **Metadata IG** (Jennifer)
 * Didn't meet last week due to cancellation.


* **IR interest group** (Bryan)
 * No one from group on call to report.


* **Security Interest Group** (Rosie)
 * Met this week.
 * Progress was made on solution for places where you can put the link to an executable.
   * Need to synchronize testing and additional efforts.
   * https://github.com/islandora-interest-groups/Islandora-Security-Interest-Group/blob/master/meetings/2017-07-05.md
 * Reporting a request from possible new member Dave T. from Catalyst IT (NZ) asking about the possibility of creating Islandora security notices for machine readable RSS feeds. The group is investigating.  


* **Oral Histories Interest Group** (Kim)
 * First meeting was on June 7th to figure out logistics and topics.
   * There are now four confirmed meeting dates with the last in October to decide if group stays active.
 * Next meeting is July 12 to discuss and develop workflows.
   * Mark McFate to demo workflow of creating oral histories.
   * https://github.com/islandora-interest-groups/Islandora-Oral-Histories-Interest-Group/blob/master/meetings/2017-07-12.md  


* **UI Interest Group** (Rosie?)
 * The group put together a new theme (Future) for the CLAW sandbox release on Tuesday of last week.
  * https://github.com/Islandora-CLAW/carapace
  * Can be viewed live at http://future.islandora.ca/  


## CLAW
* Danny Lamb has the day off and isn't on call.
* Yesterday, July 6th was the first CLAW Install Sprint Meeting
 * https://github.com/Islandora-CLAW/CLAW/wiki/Islandora-Install-Sprint-Intro-Meeting

 * Gavin reported that the primary focus of the call was to discuss what a minimal viable product (MVP) CLAW installation process or scripts would be. The conversation ranged from using shell scripts, Ansible deploy scripts and potentially Docker. It appears for now that the potential direction for deploy / installation of CLAW might be with using Ansible on Ubuntu 16.04 LTS. Additional sprints may include expansion into other operating systems e.g. Red Hat / Centos / Debian and use of containers e.g. Docker given their complexity.

 * Danny Lamb is going to release a summary stakeholder document with technical information for all to review and comment before the end of next week. The idea being that this document will then be used to attempt to recruit resources (developers, sys-admins, documentarians, testers etc) from various institutions for specified periods of time (sprints). All are welcome to join.  

* Melissa has held off on officially and globally announcing the Future theme as there is additional work to be done on the backend but will be shooting for a Monday, July 10th release.


## Islandora Camps

* OR2017
 * Melissa: Great event but smaller than past gatherings i.e. 350 +/- attendees.
  * Presented at the Repository Rodeo on the first day. Good session with six different repos represented Fedora, Samvera, EPrints, Invenio, Islandora and DSpace .
  * Good Q & A session as well.
  * Also presented two CLAW sessions
   * Melissa gave a general update of Claw update with:
     * an additional focus on installation and migration.
     * additional call to actions for resources etc.
   * Nick gave tech overview of Claw with the sandbox launch.  
 * There was a lot of love for Islandora given during the API-X presentation
   * CLAW's micro-services architecture a very good focus in this sphere.
 * While there was a small table for Islandora, Melissa was able to give away a load of laptop stickers.

## Round Table

* Rosie
  * Have a cool module to share. https://github.com/matt474/Islandora-thumbnail-selector
    * Allows selection of the collection thumbnail. Needs additional documentation and licenses.
    * Installed on repo and working through it.
  * Still mid-migration for a lot of sites.
  * Also working on a QA type module for collection for PEI catalog cards.
    * In alpha process: https://github.com/matt474/Islandora-QA
    * Able to correct OCR and parsed with image on one side and mods form on other. Includes HOCR!
  * Still spending with Claw and mapping.

* Carol
	* Mostly trying to move content off of older systems by the fall.
  * Just creating lists of new content for digitalization.
  * A lot of maintenance over the summer.
  * Mark Jordan thanked Carol for Jared's time in the documentation and code cleanup efforts for the [Move to Islandora (MIK)](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwj5_7Ck4vfUAhUDHT4KHUmGA14QFggmMAA&url=https%3A%2F%2Fgithub.com%2FMarcusBarnes%2Fmik&usg=AFQjCNGtBMNeAknUXE9RH0Y-AX31luVEdA) tool.

* David
  * Andrew put a message out on Fedora mailing list with the posted Draft for the Fedora Working API spec.
    * There will be a 4 month contribution review and comments.
    * The Draft is here: https://groups.google.com/d/msg/fedora-community/C7T0T9fZpuk/r_uAKr0CAQAJ
    * There are goals to be met prior to it becoming a (release?) candidate.
    * Work to be start in September with sprints along with figuring out how to bring in other implementations of the spec into compliance with the API spec by the end of the year.
  * There will be a Fedora camp in Texas in October. There are still spots left for the hands-on 3 day training https://wiki.duraspace.org/display/FF/2017-10+Fedora+Camp+Texas

* Jordan
 * Last month had an  [article](http://lj.libraryjournal.com/2017/06/digital-content/marmot-launches-digital-archive/#_) published about their platform with a "shout out to Islandora."
  * Currently open only to those with full membership but looking to expand to an East Coast audience.
  * Islandora results after 2nd result https://opac.marmot.org/Union/Search?basicType=&genealogyType=&view=list&lookfor=world+war+ii&basicType=Keyword&genealogyType=GenealogyKeyword&searchSource=local&showCovers=on

* Diego
  * Coming back up to speed after being out for a week.
  * Will be showcasing IIF stuff this week and with presence on the forums but back to full form for next week.

* Melissa
 * Not much to report but has news about potential Islandora Camp locations for 2018 in Europe and Central US.

* Kim
 * Kirsta sent out a [message](https://groups.google.com/forum/#!topic/islandora/AbeguA9wgoo) about Oral Histories tagged releases and issues

* Gail
  * Not a lot of Islandora work at the moment.
  * Looking to contribute to the Entities module.

* Gavin
  * Common Media has a new DRS Team Lead, Derek M. and that he'll be taking over Gavin's duties for the Roadmap Committee calls. Gavin now focusing primarily on DevOps, Islandora infrastructure, ISLE and other projects for Common Media. Derek and/or Gavin to lead RM meeting in next two weeks.

* Mark
  * Since filing the [Jira issue](https://jira.duraspace.org/browse/ISLANDORA-2007) re Add link to downloadable file in OAI-PMH metadata Mark has been learning a lot about OAI-PMH.
  * Loading more stuff into Islandora with new collections of material. Large quantities and short timelines!
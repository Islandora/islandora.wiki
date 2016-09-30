* Chair: Will Panting
* Notetaker: Mark Jordan 

Per: [Schedule](https://docs.google.com/a/islandora.ca/document/d/1htjJ_HjZ9r8iv3oIGJ2vdAJwtd4-YAaIRoocvZhcIjM/edit#heading=h.yky9repqlqyb)

* Attending: 
	
* Apologies: 


# Agenda

## Old Business

* [Previous meeting notes](https://github.com/Islandora/islandora/wiki/Roadmap-Meeting-September-16-2016-11:30-am-AST) 

* 7.x-1.8 Release
  

## New Business  


## Interest Group Updates

* **Documentation IG** (Melissa): 
* **Dev Ops** (Mark Jordan): 
* **Metadata IG** (Jennifer):
* **IR interest group** (Mark):
* **Security Interest Group** (Will): 
   
## CLAW

* September sprint:
  * [Sprint Milestone](https://github.com/Islandora-CLAW/CLAW/milestone/13)
  * [MVP](https://docs.google.com/document/d/19Jn9o-QFM-maBNjLu-heRh95Gnw65kL4fzq_iO-BajI/edit?usp=sharing)
  * Sprints moving forward
* CLAW Calls:
  * [September 21](https://github.com/Islandora-CLAW/CLAW/wiki/September-21%2C-2016)
  * [September 28](https://github.com/Islandora-CLAW/CLAW/wiki/September-28%2C-2016)
* Cross community discussion
  * Fedora Tech meetings: Every Thursday, 11am EST. 
    * [September 22](https://wiki.duraspace.org/display/FF/2016-09-22+-+Fedora+Tech+Meeting) 
    * [September 29](https://wiki.duraspace.org/display/FF/2016-09-29+-+Fedora+Tech+Meeting)
  * API-X
  * Performance/Scaling
    * [September 26](https://wiki.duraspace.org/display/FF/2016-09-26+Performance+-+Scale+Meeting)
  * PCDM
     * [October 6](https://github.com/duraspace/pcdm/wiki/October-6,-2016)
  * Import/Export
    * [Design](https://wiki.duraspace.org/display/FF/Design+-+Import+-+Export)
    * [Sprint meetings](https://wiki.duraspace.org/display/FF/Import+-+Export+Sprint+Meetings)
    * [fcrepo-import-export](https://github.com/fcrepo4-labs/fcrepo-import-export)
    * [Penn State Concentrate](https://groups.google.com/forum/#!msg/islandora/sU0na35e1MY/_F1AMIr1BAAJ)
    * [Phase 1 report](https://groups.google.com/forum/#!topic/fedora-community/_f5sT0Z0UVI)
    * [Phase 2 BagIt](https://groups.google.com/d/msg/fedora-community/FEUmoVKX5BQ/38iHg4MwAQAJ)

## Islandora Camps
 
* iCampMO: 
* Islandoracon:  
* iCampEU 2017
 
## Round Table

## Next meeting: Oct. 14
* Chair: Mark Jordan
* Notes: Gavin Morris

# Minutes



## Attending

Rosie, Danny Brian, Nick, David, Jordan, Melissa, Carell, Kirsta, Diego, WIll, Gavin, Mark J.

## Regrets

Kim, Mark B., Gabriela, Jean, Jen

## Business arising from previous minutes

None.

## 7.x-1.8 release

Danny reports lots of progress, testing is moving forward. Deadline is Monday. No blockers yet. We have buffer time in case we get lots of red on the spreadsheet. Kudos to Don Richards (documentation) and Janice Banser (auditing). Delegation of these responsibilities is working well.

Excellent job Danny!

## IG updates

* Documenation (Melissa): [Minutes of last meeting](https://github.com/islandora-interest-groups/Islandora-Documentation-Interest-Group/blob/master/meetings/2016/Meeting-Notes-2016-09-27.md); Long-term plan for documentation; Robin Dean is exploring some options. Rosie asked "are documenters using HEAD or the release VM". Melissa: The release VM. Follow up Q from Rosie: Is there a procedure for letting the docs team know when there is a change to HEAD. Will commented that it's up to the person creating the need for an update to docs. Example: While https://github.com/Islandora/islandora_solution_pack_audio/pull/133 was pending there was a change in the documentation that impacted this PR.
  * Nick reminded us that if a PR needs changes in docs, that should be stated in the PR template. Rosie will follow up with Jennifer about the PR.
* DevOps (Gavin): Last meeting saw discussion around outstanding PRs, testing the compound batch, upcoming Kansas iCamp. Meeting notes will be up shortly.
* Metadata IG: Group hasn't met since last Roadmamp meeting.
* IR IG (Donald): Donald was at last part of the meeting; notes are at https://github.com/islandora-interest-groups/Islandora-IR-Interest-Group/blob/master/meetings/2016-09-22.md. Highlights include use cases for CLAW; "generic" Scholar module.
* Security IG (WIll): Haven't met since last Roadmap meeting.

## CLAW update (Danny and Nick)

* September sprint wraps up today
  * "soft launch" of the MVP document - it's now public!
  * Looking WebAC's granularity
  * Looking at Readthedocs
* MVP
  * Feedback requested, feedback requested, feedback requested.
  * It's not a specification, is a "jumping off point" for use cases and discussion
  * Shout out to Amherst College's contributions
  * Fedora side is fairly fleshed out, work on Drupal continues.
* Future sprints
  * Two weeks on/two weeks off is probably too fast-paced
  * Danny is recommending scheduling sprints on a more ad hoc basis based on new tickets
  * Now that MVP is becoming better defined, sprints can be based on that
* CLAW calls
  * Sept. 22: authorization via Drupal; PRs against installation tools
  * Sept. 28: documentation; JSON-LD serializer
* Cross community discussion
  * Fedora Tech meetings
    * 4.7.0 release (Jared is release manager). Testing against release candidate should wrap up within 3 weeks.
  * API-X
    * Finalizing CRUD, fixity, batch operations
  * Performance/Scaling
    * Big update: infrasturcture is now in place to do Test 1 ("the big one")
    * These tests require *lots* of infrastructure
  * PCDM
    * Nex call is upcoming: https://github.com/duraspace/pcdm/wiki/October-6,-2016
    * New committer: Christine Harlow
  * Import/export
    * Nick spent last week at Penn State time running the [Phase 1 sprint](https://groups.google.com/forum/#!topic/fedora-community/_f5sT0Z0UVI)
    * BagIt profiles are being implemented for MetaArchive and AP Trust
    * Phase 2 is [coming up]https://groups.google.com/d/msg/fedora-community/FEUmoVKX5BQ/38iHg4MwAQAJ)

## Islandora Camps (Melissa)

* iCamp MO (Oct. 12-14): registration is current at 33, which is great.
* Islandoracon: Not much new to report. CFP is open, closes mid December. Proposing post-conference events are encouraged.
* iCampEU 2017: Group discussed location of this camp. Announcement coming soon.

## Round table

* Melissa: NTR
* Danny: NTR
* Brian: NTR
* David: NTR
* Diego: NTR
* Donald: NTR
* Gavin: NTR
* Jordan: NTR
* Kirsta: NTR
* Mark J.: NTR
* Nick: NTR
* Rosie: Upgrading some sites to Drupal/Islandora 7.

## Next meeting: Oct. 14

* Chair: Mark Jordan
* Note taker: Gavin Morris
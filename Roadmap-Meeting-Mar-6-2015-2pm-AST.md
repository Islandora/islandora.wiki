* Chair: Paul 
* Notetaker: Melissa (for Stephen)

Per: [Schedule](https://docs.google.com/a/islandora.ca/document/d/1htjJ_HjZ9r8iv3oIGJ2vdAJwtd4-YAaIRoocvZhcIjM/edit#heading=h.yky9repqlqyb)

* Attending: Paul Pound, Melissa Anez, Jen Eustis, Mark Cooper, Nick Ruest, Nigel Banks, Donald Moses
* Apologies: Mark Leggott, Stephen Davidson, Gabriela Mircea, Kirsta Stapelfeldt

## Old Business

* [Previous meeting notes](https://github.com/Islandora/islandora/wiki/Roadmap-Meeting-Feb-20-2015-2pm-AST) (for review)
   
        
_Interest Groups_

* **Preservation Interest Group** (Donald/Nick)
   * No updates. Concentrating on use cases
   * PREMIS working group may take an interest in the audit services sprint happening in Fedora 4 
      * use cases are in place and will be transposed into JIRA tickets for sprint works
      * This effort will provide an audit log for Fedora 3-> 4 migrations
      * [PROV-O vs PREMIS](https://wiki.duraspace.org/display/FF/Audit+Service+PROV-O+vs+PREMIS)
* **Archival Interest group** (Melissa)
   * No updates. Need to find new convenor(s). Melissa to put out call on the listserv.
* **Fedora 4 Interest Group** (Nick) 
   * Nick and Danny had a pseudo- sprint during Code4Lib.
     * Danny did a proof-of-concept and presented at Code4Lib
     * Tech design docs have bene updated
     * Codename: Atonement. Trying to fix past mistakes.
   * Larger group met on Feb 27th
      * [Report to the community](http://islandora.ca/content/islandorafedora-4-project-update-ii)
      * Fedora Community (Hydra/Islandora) data model is now the Portland Data Model
   * Nick used mkdocs to build documentation in Github.
      * [docs](http://islandora-labs.github.io/islandora/)
      * [how to make docs](http://islandora-labs.github.io/islandora/technical-documentation/docs-build/)
   * Devops/vagrant stuff has been updated.
      * No more chef. Too much overhead.
      * Now done with plain old bash scripts. Takes about five minutes to deploy.
   * Focus for the rest of the month is Migration. Danny is 95% on the project starting Monday, and will work with Mike Durbin on migration.
      * Migration will happen in three parts: top level moves over, simple objects and container objects move over, then children move over.
      * Danny will also chop out tasks that can be completed by contributed/volunteer developers, with Nick's help (from PASIG). These will be recorded as tasks in the GitHub repo. 
* **GIS Interest Group** (Melissa or Donald) 
    * Next meeting is March 13th, 2:00 PM AST
* **Documentation Interest Group** (Kirsta)
   * [New organization of docs](https://wiki.duraspace.org/display/ISLANDORA715/Start) to be released with 7.x-1.5
 
_Islandora Camp updates_

* [iCampEU2](http://islandora.ca/camps/eu2015)
    * 5 registrants + 4 promises
        * Camp will go ahead. The question now is if we can afford Alan for the dev track.
* [Islandora Conference](http://islandora.ca/camps/conference2015)
   * still scheduling next meeting
* iCampCT - Will happen in last week of October. Just needs the location finalized.
 
Component offer - [Islandora Form Fieldpanel](https://groups.google.com/forum/#!topic/islandora/lPYiva1Y_vI) - Ashok Modi <-- will need some review according to the LSAP. Went through the major steps. Readme adheres to standards. 
  * Code looks solid. Donald has played with it but would like to try the latest version. In use in production at DPL. 
  * Nigel did a quick test during the meeting. Vote held: + 1 from all present. Melissa will follow up with absentees.

CLAs

* Should we publish a public list, like [Duraspace](https://wiki.duraspace.org/display/DSP/Contributor+License+Agreements) and [Hydra](https://wiki.duraspace.org/pages/viewpage.action?title=CLA+submission+list&spaceKey=hydra)?
      * If so, where does it live?
         * Nick to try a proof on concept hosting it in Github with mkdocs
* Message to the community (again, like [Hydra](https://groups.google.com/forum/#!msg/hydra-tech/vLdaZxLn7zg/4AV_6e1517MJ) )
   * Nick and Melissa will draft a message for Islandora, to be approved by Roadmap
     
## New Business

* Roundtable

* Jen: UCT got funding to work with dgi. They will bring their Islandoras all to the latest version.
* Nick: Release updated. Today is RC day. README and License audit is almost done. A few bug fixes creeping in under the wire. Nick will tag and pull together a release VM and put it up on Dropbox. York has some extra space to hist VMS, so we can have more than one at once.
* Nigel: Islandora Sync is getting some love. Image Annotation has some small fixes. Mostly client work otherwise. Something mysterious and exciting for ingest is coming, but if Nigel told us...

 
## Closing Remarks

Next meeting: March 20
   * Chair: Stephen
   * Notetaker: Kirsta 
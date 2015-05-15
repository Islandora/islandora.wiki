* Chair: Jennifer
* Notetaker: Mark

Per: [Schedule](https://docs.google.com/a/islandora.ca/document/d/1htjJ_HjZ9r8iv3oIGJ2vdAJwtd4-YAaIRoocvZhcIjM/edit#heading=h.yky9repqlqyb)

* Attending: Melissa, Paul, Nick, David, Donald, Jen, Mark, Nigel
* Apologies: 

## Old Business

* [Previous meeting notes](https://github.com/Islandora/islandora/wiki/Roadmap-Meeting-May-1-2015-2pm-AST)

- **no comments on old business**

_Interest Groups_

* **Preservation Interest Group** (Donald/Nick)

Work related to technical metadata, migration ongoing. Opportunity for F2F meeting at conference in Augest.

* **Archival Interest group** (Melissa)

Nothing to report. Expect June / July update.

* **Fedora 4 Interest Group** (Nick) 

Prelim. agenda out for meeting next Friday (05/22). Expect lots of updates. Migration utils. Drupal integration. Upgration pilots.

* **GIS Interest Group** (Donald) 

James wants to step down as chair. Interest Group may disband.

https://github.com/Islandora/Islandora-GIS-Interest-Group/blob/master/meetings/03.md

https://docs.google.com/feeds/vt?gd=true&id=1lK484HouAJTB5I-NRDrTQNMII4UEiivjOKsP4rZHm7Q&v=0&s=AMedNnoAAAAAVVZEcGdjFO7F00hX5RB0ZPGva45XGrNE&sz=s220

* **Documentation Interest Group** (Melissa)

May 28th meeting.

* **Dev Ops Interest Group** 

Meeting postponed. No updates.

* **Metadata Interest Group**

Call for meeting July / August.

* **General discussion**

No topics.
 
_Islandora Camp updates_

* [iCampEU2](http://islandora.ca/camps/eu2015)

Smallish attendance, but self sustaining. Big dev track. Small admin track. Will use a hosted VM instead of usb sticks. VM too slow.

* [Islandora Conference](http://islandora.ca/camps/conference2015)   
    * More promotion needed. Please spread the word
    * CFP extension closed today

Call for proposals flood!
Publish schedule next week -- for presentations and workshops.

* iCampCT

Planning underway.

_CLAs_

* Draft [notice to the community](https://www.dropbox.com/s/xjswmq14groccbc/islandora-cla-email.txt?dl=0) for review

No concerns.

* Concerns remain over the language of our CLA regarding patents. Please see suggestions [here](https://docs.google.com/document/d/1jSuWhBCFwV3g85_42XmWtHiAGoNhL7WEyFkctbza16s/).

GPL2 vs 3 (latter is fine for Drupal, 3 is issue for some institutions). Concerns about patent portfolio in CLA. So could bring CLA more in line with GPL. Complicated. Needs to be evaluated.

## New Business

_Discussion: Create a contributing section/appendix on the confluence wiki (nruest)_

Aim to avoid confusion about how to contribute. Make more consistent and put information in one place (clear for devs vs. users). Nick will do work and labor (draft for approval):

http://islandora-labs.github.io/islandora/contributing/contributing/

_Discussion: Moving non-release modules out of Islandora GitHub organization over to Islandora-Labs (nruest)_

Things in main islandora repository should be just for release. If it's not for release it should be in labs. This will clean things up.

Question: is process to get things in labs the same as for main? Nick: No. It's a collaborative space. When / if ready for promotion goes through regular contribution process. Otherwise labs is just a place to share and collaborate. Low bar for entry - get community participation.

Melissa: good to move old stuff out of main repository. Labs good home for the obscure =)

Nick: moving things is simple.

Question: what about deprecated modules? Nick: possibly another org "islandora-deprecated"? David: good idea to keep deprecated separate. This is stuff that no one will work on again vs. labs, stuff that is being worked on.

Question: (Donald) Harvest? Go looking to put stuff in labs. David says Fedora will encourage projects be added to labs for community interest.

Nick is starting list of things to move, for next meeting to review.

_Discussion: [Islandora ontology](https://github.com/Islandora-Labs/islandora_ontology)_

https://github.com/islandora-labs/islandora_ontology

Should this be published? Nick happy to lead charge. Decisions to make over versioning. Predicates will migrate to Fedora4.

David thinks it's a good idea to publish. Recommends moving to Fedora4 terms where possible.

Question: RELS-EXT not reflected in Fedora ontology? Nick: these are predicates from the Islandora code base:

https://github.com/Islandora-Labs/islandora/blob/7.x-2.x/docs/technical-documentation/islandora-namespace-predicates.md

https://github.com/Islandora-Labs/islandora/blob/7.x-2.x/docs/technical-documentation/fedora-namespace-predicates.md

RELS-EXT and RELS-INT comes over as properties for object via migration-utils. For F3 to F4 migration:

https://github.com/fcrepo4-labs/migration-utils/pull/13/files

Can be tested now! (ask Nick).

Islandora ontology is partly for documentation, partly for implementation where existing ontologies (Fedora 4, elsewhere) don't have "coverage" for the predicate.

Nigel also recommends publishing. Good reference for people. Nick: If published html files will need to be added to islandora.ca (ontology folder). Donald: sounds good. Then, we have an ontology!

## Roundtable

- David. F4 new release soon. Java 8 support and audit service. And: https://wiki.duraspace.org/display/FF/Proposed+Workshop+Training+Modules+and+Structure
- Nick. Testing audio solution pack with RS64.
- Paul. New Islandora Sandbox 7.x-1.5 soon.

## Closing Remarks

No remarks.

Next meeting: May 29
Chair: Donald
Notes: Paul
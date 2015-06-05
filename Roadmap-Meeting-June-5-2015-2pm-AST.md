* Chair: Donald
* Notetaker: Paul

Per: [Schedule](https://docs.google.com/a/islandora.ca/document/d/1htjJ_HjZ9r8iv3oIGJ2vdAJwtd4-YAaIRoocvZhcIjM/edit#heading=h.yky9repqlqyb)

* Attending: 
* Apologies: Nick Ruest

## Old Business

* [Previous meeting notes](https://github.com/Islandora/islandora/wiki/Roadmap-Meeting-May-15-2015-2pm-AST)

* Re-org of [git repos](https://gist.github.com/ruebot/db34a4405c6110a40306)

* Create a contributing section/appendix on the confluence wiki. [Draft](http://islandora-labs.github.io/islandora/contributing/contributing/)

* Islandora Ontology - [published](http://islandora.ca/content/islandora-ontology)! (nick)
  * [Islandora RELS-EXT](http://islandora.ca/ontology/relsext/#)
  * [Islandora RELS-INT](http://islandora.ca/ontology/relsint/#)

_Interest Groups_

* **Preservation Interest Group** (Donald/Nick)

* **Archival Interest group** (Melissa)

* **Fedora 4 Interest Group** (Nick) 

* **GIS Interest Group** (Donald) 

* **Documentation Interest Group** (Melissa)

* **Dev Ops Interest Group** 

* **Metadata Interest Group**

* **General discussion**

No topics.
 
_Islandora Camp updates_

* [iCampEU2](http://islandora.ca/camps/eu2015)

* [Islandora Conference](http://islandora.ca/camps/conference2015)   

* iCampCT

_CLAs_

* Draft [notice to the community](https://www.dropbox.com/s/xjswmq14groccbc/islandora-cla-email.txt?dl=0) for review. Time to publish?

* Concerns remain over the language of our CLA regarding patents. Please see suggestions [here](https://docs.google.com/document/d/1jSuWhBCFwV3g85_42XmWtHiAGoNhL7WEyFkctbza16s/). Further discussion? Next steps?


## New Business

_Discussion: Create a contributing section/appendix on the confluence wiki (nruest)_

Aim to avoid confusion about how to contribute. Make more consistent and put information in one place (clear for devs vs. users). Nick will do work and labor (draft for approval):

http://islandora-labs.github.io/islandora/contributing/contributing/

_Discussion: Moving non-release modules out of Islandora GitHub organization over to Islandora-Labs (nruest)_

Things in main islandora repository should be just for release. If it's not for release it should be in labs. This will clean things up.

Question: is process to get things in labs the same as for main? Nick: No. It's a collaborative space. When / if ready for promotion goes through regular contribution process. Otherwise labs is just a place to share and collaborate. Low bar for entry - get community participation.

[Here](https://gist.github.com/ruebot/db34a4405c6110a40306) is a list.

Melissa: good to move old stuff out of main repository. Labs good home for the obscure =)

Nick: moving things is simple.

Question: what about deprecated modules? Nick: possibly another org "islandora-deprecated"? David: good idea to keep deprecated separate. This is stuff that no one will work on again vs. labs, stuff that is being worked on. David says Fedora "team" encourage projects be added to labs for community interest.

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

Nigel also recommends publishing. Good reference for people. Nick: If published html files will need to be added to islandora.ca (ontology folder).

## Roundtable


## Closing Remarks


Next meeting: June 12? Another conflict for OR2015. Reschedule?
Chair: Paul
Notes: Mark C
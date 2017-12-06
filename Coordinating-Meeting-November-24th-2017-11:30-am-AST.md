* Chair: David Wilcox
* Notes: Anna St.Onge

Per: [Schedule](https://docs.google.com/a/islandora.ca/document/d/1htjJ_HjZ9r8iv3oIGJ2vdAJwtd4-YAaIRoocvZhcIjM/edit#heading=h.yky9repqlqyb)

* Attending: Melissa Anez, David Wilcox, Carrell Jackimiek, Mark Jordan, Danny Lamb, Rosie Le Faive, Gabriela Mircea, William Panting, Anna St.Onge 

# Agenda

## Old Business

* [Previous meeting notes](https://github.com/Islandora/islandora/wiki/Coordinating-Meeting-November-10th-2017-11:30-am-AST)
* LSAP - Islandora Usage Stats Callbacks (from [Oct. 27 meeting](https://github.com/Islandora/islandora/wiki/Coordinating-Meeting-October-27th-2017-11:30-am-AST)) 
* Org chart vote results and next steps

## New Business  


## Interest Group Updates

* **Documentation IG** (Melissa)
* **Dev Ops** (Gavin)
* **Metadata IG** (Rosie)
* **IR interest group** (Bryan)
* **Security Interest Group** (Rosie)
   
## CLAW

## Islandora Camps

## Round Table

## Next meeting December 8th
* Chair: Anna St.Onge
* Notes: Gabriela Mircea

# Meeting Notes

## Old Business
 
* LSAP for Usage Stats call back - more to discuss?
MJ: Committee had some comments on previous meeting - needed to review module for adherence to basic Islandora coding standards and security and permissions. I believe they were addressed.
MA: it can come up for a vote. Brian is not here this week. 
MJ: I can speak on Brian's behalf. See: here (https://github.com/FLVC/islandora_usage_stats_callbacks)
DW: Anything more? Should we hold that vote?
MA: trying to get through step 2 for coding standards. See : here (https://islandora.ca/developers/lsap) 
MA: step 3 looks like we've covered it onto step 4.
We voted (all +1 from on the call) will follow up with rest via email.

* Previous votes on org chart 
* MA: vote was positive - has passed. See [here](https://drive.google.com/file/d/0B6EMDAWm-p57VnhxVmdmaFNVd3M/view) MJ may have a SFU graphics person to fancify the org chart (colour, sprinkles, etc.). RLeF: make sure to include the square.

## New Business

* Interest Group Updates
* **Documentation IG** (Melissa) - nothing new
* **DevOps** - nobody here to report
* **Metadata** - nothing new to report
* **IR** - Bryan is not here. Nothing to report
* **Security** (Rosie) - nothing new to report

## CLAW

* DL: wrapped up spring recently. Lots of things have been done. We're on the path. Single instance for Ubuntu is pending from UTSC. Might roll in today. We will be deprecating CLAW Vagrant and moving people into Ubuntu. Things are moving along. Nicest aspect of the sprint: contributions from Andrea from Serbia and also a vendor from NZ (Catalyst?) Frederick Leon who is helping out with pull requests and contributing. Danny is looking into the [Context model](https://www.drupal.org/project/context) as a potential replacement for Rules because it will satisfy several use cases. 
* MJ: UofCantebury is getting involved, we should encourage them. They're also involved in [KOHA](https://www.catalyst.net.nz/products/library-management-koha), the OA integrated library system in NZ. They have also signed a CCLA. 

## Camps

* confirmation that EU camp will be June 20-22 at UofLimerick. Thanks to Rosie and Danny who will be organizing the event while Melissa is away. 
* aiming for a fall 2018 camp in US confirmation soon

## Roundtable

* Melissa: nope
* Carrell: nope
* Anna: nope
* Danny: nope but wait! Islandora Spec - release candidate will come out for open critique over a month. Will probably start this Monday. See [here](https://fcrepo.github.io/fcrepo-specification/). Please read if you can. Feedback always appreciated.
* Gabriela: nope
* Mark: problems indexing ancestors into Solr. "search within this collection" requires a Gsearch change. Half objects have it, half do not. Pattern is not clear. It is inconsistently messed up, which is frustrating. Also giving lightening talk at BC C4L. Will share slides when they exist. ([link](https://docs.google.com/presentation/d/1Ymp2BuB3kq-3cvFSuQRoS8EWMIx4LWSDP_MJOE5_GkQ/edit?usp=sharing) added 2017-12-06)
* Rosie: Q for group about core Islandora to find orphan objects if something goes messy (i.e. uploading a book that goes screwy and your orphan objects get scattered all over the place)
*Discussion*: Suggestion to use Islandora_batch or [this](https://github.com/bondjimbond/islandora_orphaned_objects). Should we ask Brandon to propose that it go through LSAP?
* Will: Implementing John Greene's work. Might be more pull requests in future. Aiming for IIIF functionality.
* David: not much going on at the end of the year. Danny, talk about Islandora Spec (see above). Getting the Spec done by the end of the year is a worthy goal. A few camps will be happening next spring and fall when details are settled. Running tests : test suite is in java - not complete yet but in the repo. See [here](https://github.com/fcrepo4-labs/Fedora-API-Test-Suite).

Next meeting is in early December. Anna will chair, Gabriela will take notes.
There was no other business so The Canadians dispersed. 
* Chair: Melissa Anez
* Notes: Janice Banser

Per: [Schedule](https://docs.google.com/a/islandora.ca/document/d/1htjJ_HjZ9r8iv3oIGJ2vdAJwtd4-YAaIRoocvZhcIjM/edit#heading=h.yky9repqlqyb)

* Attending: Janice Banser, Don Richards, Jeffrey Rubin, Melissa Anez, Martha, Michael Kemezis, Wei Xuan, Will, Marcus Barnes, Danny Lamb, Lydia Motyka, Jonathan Green, Common Media (Gavin)

# Agenda

## Old Business

* [Previous meeting notes](https://github.com/Islandora/islandora/wiki/Coordinating-Meeting-March-29th-2018-11:30-am-AST)
* [CoC Survey](https://docs.google.com/forms/d/1qOwGvTlB-8DdoMs1eQ-aGCdaNSifTKXzB7Klj620v5k) is still ongoing 

## New Business 

* [Islandora at CNI](https://docs.google.com/presentation/d/174TB71JmN_HjJ3DMkkufZqp3JeD1vWGWhDz45GrnDPM)
* [Islandora at OR2019](https://islandora.ca/content/islandora-or2019)

## Interest Group Updates

* **Metadata IG** (Rosie)
* **IR interest group** (Bryan)
* **Security Interest Group** (Don R)
* **ISLE Interest Group**
   
## Islandora 8

## Islandora Camps

* iCampEU
* Islandoracon

## Round Table

## Next meeting April 26

* Chair: Melissa Anez
* Notes: Jonathan Green

# Minutes
## Old Business

* [Previous meeting notes](https://github.com/Islandora/islandora/wiki/Coordinating-Meeting-March-29th-2019-11:30-am-AST)
  * Question from ICG - is 7x release this year still happening in Aug? Want to get LASIR (scholar) ready in time with release.
    * Yes, will be starting recruitment in May.  Working on getting release managers. Exact timelines determined by release managers -- hamburger/lobster - support for retiring lobster and replace with new diagram
* [CoC Survey](https://docs.google.com/forms/d/1qOwGvTlB-8DdoMs1eQ-aGCdaNSifTKXzB7Klj620v5k) is still ongoing. is still ongoing - haven’t had a lot of response yet, would like more.  CC please take survey and encourage colleagues as well.  

## New Business 

* [Islandora at CNI](https://docs.google.com/presentation/d/174TB71JmN_HjJ3DMkkufZqp3JeD1vWGWhDz45GrnDPM)
  * Melissa presented Islandora 8 - very well received, good sized audience. 	Questions after, discovered another Islandora 8 pilot project, Kent State. 
  * [Slidedeck](https://docs.google.com/presentation/d/174TB71JmN_HjJ3DMkkufZqp3JeD1vWGWhDz45GrnDPM)
* [Islandora at OR2019](https://islandora.ca/content/islandora-or2019) -- doing a couple of talks, compiling list of sessions about Islandora, taking part in Repository rodeo.

## Interest Group Updates

* **Metadata IG** (Danny/Michael) [Meeting notes](https://github.com/islandora-interest-groups/Islandora-Metadata-Interest-Group/blob/master/Meetings/2019_04_08.md) - Is it okay to mint full entity and when is it not okay.  Using certain fields for physical location and does anyone use it for search?
* **IR interest group** (Bryan) NTR
* **Security Interest Group** (Don R) -- 2 security alerts, one of the patches still be pulled.  Exploit within the forms, found student could copy/paste from Word into title field and then couldn’t edit the form and also found could execute code within any of the fields.
  * Response workflow wasn’t fully followed, trying to get people involved.  Danny will remove security tag so it is discoverable. 
  * Danny talked about making security issues open to all committers, but keep off public Github. Good idea to review workflow for security issues.  Send to TAG to review, add to next agenda.

* **ISLE Interest Group** - Gavin trying to work on 1.1.1 release next week and starting work on dashboards and automated testing. 
   
## Islandora 8
 * Testing sprint beginning next week on Islandora 8 
 * Working through some test cases, Nat made [spreadsheet](https://docs.google.com/spreadsheets/d/1K0OlrN4xE-jRKX7-zJCFhL980YjQBQZyKqqCGyScyZ8/edit?usp=sharing) of test cases from draft document.
 * Made pass through first documentation sprint, pushed up to github pages for people to see https://islandora-claw.github.io/CLAW/
 * Many thanks to all the volunteers, it's coming together!
 * Getting 1.x milestones in github to filter out what going to fix and not before release. After testing sprint will be close to release. On track for May 1
 * [Sign up for testing sprint](https://docs.google.com/spreadsheets/d/1s5GCs9zrJsXevOulyRehpC-wdn4ShOVvEeaHDN_A2eo/edit?usp=sharing). 

## Islandora Camps

* iCampEU  -16 registrations so far.  Good schedule of user presentations
* Islandoracon
  * CFP is closing on the 19th.  Might extend. 
  * Looking at Camp schedule for 2020, nothing scheduled yet


## Round Table
Don - [recruiting for a developer](https://groups.google.com/forum/#!msg/islandora/_F3ClakFDUo/SMghUwytBwAJ) (unofficially 2 positions open as retirement upcoming) 
Marcus - Nat working on Islandora 8, focussed on getting collections in, and cleanup, will probably be some bug report coming in.

Martha
* [May hackdoc event](https://islandora-collaboration-group.github.io/icg_information/hack_docs/RPI/) in Albany, relevant if working on ISLE or Laser or in ICG institution. 
* Barnard, doing bootstrap refactoring. Advice gratefully accepted. 

Michael - question about ingesting newspapers.  Trying new ingest workflow, getting pushback, is anything beyond zip file?  Time-consuming, anyone has a better solution for doing this at scale? Any suggestions: ctda@uconn.edu
* A: Islandora multi-importer - is technical, learning curve
* A: Shared directory, transfer files, and automate process of checking data. If all checked out, ingest via cron script. If problem, will grab folder with error message to correct. Still trying out. https://github.com/utkdigitalinitiatives/Automated-Ingest-for-Continuing-Publications/
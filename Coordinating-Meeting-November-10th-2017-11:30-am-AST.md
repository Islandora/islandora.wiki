* Chair: Melissa Anez
* Notes: David Wilcox

Per: [Schedule](https://docs.google.com/a/islandora.ca/document/d/1htjJ_HjZ9r8iv3oIGJ2vdAJwtd4-YAaIRoocvZhcIjM/edit#heading=h.yky9repqlqyb)

* Attending: 

# Agenda

## Old Business

* [Previous meeting notes](https://github.com/Islandora/islandora/wiki/Coordinating-Meeting-October-27th-2017-11:30-am-AST) 
* Islandora 7.x-1.10
* New [LSAP](https://islandora.ca/developers/lsap) - [Islandora Usage Stats Callbacks](https://groups.google.com/d/msg/islandora/RTfuveOg-hg/OgFRfkmoAQAJ)
* Islandora Org chart
   * [Complex](https://drive.google.com/file/d/0B6EMDAWm-p57VnhxVmdmaFNVd3M/view?usp=sharing)
   * Time for vote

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

## Next meeting November 24th
* Chair: David Wilcox
* Notes: Anna St.Onge


## Meeting Notes

Islandora 7.x-1.10

- https://islandora.ca/content/release-notice-islandora-7x-110
- 39 people on release team, huge thanks to Diego and Rosie

Islandora Org chart

- vote on chart, will also send out email to complete voting process

New Business

- Question about discoverygarden Islandora 8 and Fedora 3 - how does it fit with the Foundation?
- Original announcement: http://www.discoverygarden.ca/blog/2017/11/3/announcing-drupal-8-islandora-port
- Statement about relation to Foundation: https://groups.google.com/forum/#!msg/islandora/jxXNtHcJ8GM/dxiRlyAgCQAJ
- discoverygarden needed the move to Drupal 8 from clients regardless of the state of CLAW
- discoverygarden supports CLAW through its contributions to the Islandora foundation, but does not contribute developer time at the moment
- Will will request more information from the discoverygarden team about their opinions on CLAW design and implementation

- Interest in broadening or articulation of Islandora Foundation goals: https://islandora.ca/if/goals. Bring all suggestions to the Board.
- David Keiser-Clark is interested in forming a working group to review goals and hopes to solicit volunteers. Will run by Islandora Consortium Group ICG.

Isle Update

- https://github.com/Islandora-Collaboration-Group/ISLE
- ISLE Steering Committee currently testing first release of Docker containers.
- Lot of documentation completed.
- Next Public ISLE Updates meeting: Tue, November 14, 3:30pm – 4:00pm, https://zoom.us/j/605528657
- December 1 - current date for testing prototype

Interest Group Reports

- DevOps - Met yesterday, will try to get more people to attend and reach out to the community to get feedback on the group
- Metadata - Met a couple weeks ago, discussion about moving metadata into linked data models, how to pre-index, read an rdf graph to get some sense of metadata. Mint URIS separate objects for everything based on CLAW call discussion, transitional thing hold data in house, identify and figure out what already exists out there then to link to it. Make separate objects instead of using strings to ease that whole process. Possibly more add ons and things in the stack, such as Apache Stanbol entityhub letting you cache the things you link out to, if the website is down you can still search sort and site still functions. More from CLAW notes: https://github.com/Islandora-CLAW/CLAW/wiki/November-8%2C-2017. Hoping to explore in practice what this might look like in the next coming months. Shifting roles in co-convenors. Next meeting this coming Monday
- IR - Next meeting Nov. 30. Last meeting looking at easyIDs handles etc.
- Security - Meeting postponed to next week.

CLAW

- Currently in mid-sprint, push on the installation front
- Ansible installer - Nat on feature parity with vagrant, Jon Green with multi-server setups with Jared, Adam Soroka, Library in Serbia working on support
- Nat voted in as a new CLAW committer
- Scripts to build first dockerized, a lot of back and forth and decisions still so not yet at the point to approach ISLE. Ultimately there will be coordination and communication between CLAW and ISLE

Camps

- One confirmed for next year

Roundtable

Bryan - FSU, upgrading Islandora membership to become full partners yay

Carrell - Jared in the sprint, Jonathan Roby on his first sprint as well

Danny - Next draft of Fedora specification will be released in the next coming weeks

David - Colgate and RPI joining the ICG, very excited to link up with other schools since they’ve both adopted Islandora

Gavin - ISLE steering committee call today

Jonathan - IIIF support push in Islandora, few PRs, discovery garden reviewing. openseadragon iiif : https://www.palosverdeshistory.org/islandora/object/pvld:4833

Mark - gearing up to migrate existing IR to Islandora. Islandora Clone feature, testers welcome. Usage statistics at object level module in progress. noticed some sites crawling their site and with backups it’s killing the server so trying to

Melissa - about 220 installations of Islandora, a lot of great new examples

Rosie - old Islandora sites archived using the web archiving SP. for preservation only, no playback copies

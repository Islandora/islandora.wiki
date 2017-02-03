* Chair: Melissa Anez
* Notes: Mark Baggett

Per: [Schedule](https://docs.google.com/a/islandora.ca/document/d/1htjJ_HjZ9r8iv3oIGJ2vdAJwtd4-YAaIRoocvZhcIjM/edit#heading=h.yky9repqlqyb)


* Attending: 
	* Bryan Brown
	* Carell Jackimiek
	* Danny Lamb
	* David Wilcox
	* Diego Pino Navarro
	* Gabriela Mircea
	* Jordan Fields
	* Mark Jordan
	* Mark Baggett
	* Melissa Anez
	* Nick Ruest
	* Will Panting
	
* Apologies: 

# Agenda

## Old Business

* [Previous meeting notes](https://github.com/Islandora/islandora/wiki/Roadmap-Meeting-January-20th-2017-11:30-am-AST) 
* Islandora 7.x-1.9 release
* New LSAP modules:
   * Islandora Badges
      * [Post](https://groups.google.com/d/msg/islandora/mJMkDZlHGRI/fInDAggdAQAJ)
      * [GitHub](https://github.com/bondjimbond/islandora_badges)
   * Islandora Social Metatags
      * [Post](https://groups.google.com/d/msg/islandora/oqivqI4f5Zs/K5lsxAcdAQAJ)
      * [GitHub](https://github.com/bondjimbond/islandora_social_metatags)

## New Business  
 * New LSAP modules:
    * Query Registry Module
      * [Post](https://groups.google.com/d/msg/islandora/FI6dQ1rReVQ/YhNW-B3uBQAJ)
      * [GitHub](https://github.com/discoverygarden/query_registry)
 * IF funding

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

# Notes

# Notes

* Islandora 7.x-1.9 release
	* Code Freeze is March 1
	* Release Candidate Second Week of March
	* Keep reading groups and emails for notes
* LSAP modules
	* Islandora Badges
		* Will become the core module
		* Altmetrics and other modules will be submodules
	* Islandora Social Metatags
		* In [Islandora Labs](https://github.com/Islandora-Labs/islandora_social_metatags)
	* Rosie is revising the LSAP document to make things clearer.
* New Business
	* New LSAP modules
		* Query Registry Module
			* This module helps centrally configure queries via hooks.
			* [Original JIRA ticket](https://jira.duraspace.org/browse/ISLANDORA-1600)
			* Currently, SPARQL queries are hard-coded into Islandora in several places throughout various modules to provide things like lists of objects. This hard-ties us to several things - most importantly driving a huge chunk of the site display through the triplestore. 
			* Intended to accelerate development and improve page load times
			* It's a facilitory piece.
			* Nick:  where do you want this to go? Labs or Islandora? Not sure the issues this addresses are known?
			* Diego:  is there a way to see improved performance for this?  is there a way to facilitate testing?
				* Examples in module that show how the API Works 
					* As submodules
			* Melissa:  all the pieces are in place in the README, but it doesn't really explain what this does
				* David agrees
			* Mark: About LSAP documentation.  The TRAVIS-CI documenation is vague.  Can we address this?
			* Will: This is a module that helps build things.  Can't make and accept pull requests around this until this is addressed / accepted.
				* Nick:  I think this is going to ask a lot of community to have this ready for the 7.x-1.9 release.
			* Danny:  Is there a low hanging fruit query that can show what this would do in a production environment?
				* Will: I will look for one. 
			* Diego:  Why was this done as a separate module rather than against the existing API?
				* Will: Use in Islandora can be optional.
			* Diego: Has concerns about getting this in for 7.x-1.9
			* Mark Jordan:  Anything in labs that could facilitate testing?
				* Will:  Doesn't want to go that route.  Will close pull request.
			* Will: Is there a way to change our process so that things can be born out of the Foundation?
			* Nick: Labs is a great place to collaborate on some things.
				* David:  [Fedora 4 github organizations](https://wiki.duraspace.org/display/FF/F4+GitHub+Organizations)
					* Melissa will send Rosie this link.
			* Nick would like to see more than 1 maintainer on this.
			* Diego:  how many modules can we manage?  We don't have that many full time committers.
				* Mark J.:  good topic, but maybe focus on closing this and moving forward.
	* Islandora Foundation Funding
		* If you know any institutions that use Islandora, encourage them to contribute to the foundation.
		* [What's the Blue stripe](http://islandora.ca/content/whats-blue-stripe)
		* The value in generating funding
			* Travel
			* Getting the word out
			* Building the nest egg
			* Making sure 
		* [Individual memberships](http://islandora.ca/if/membership/individuals)
* Interest Groups
	* Documentation Interest Groups
		* Don Richards (Co-convener for this year)
		* [Meeting Notes](https://github.com/islandora-interest-groups/Islandora-Documentation-Interest-Group/blob/master/meetings/2017/Meeting-Notes-2017-01-24.md)
	* DevOps
		* Nothing to report
	* [Metadata Interest Group](https://github.com/islandora-interest-groups/Islandora-Metadata-Interest-Group/blob/master/Meetings/02_13_2017.md)
	* [IR Interest group](https://github.com/islandora-interest-groups/Islandora-IR-Interest-Group/blob/master/meetings/2017-01-26.md)
		* Scholar workshop
			* Devin and Keila
		* How CLAW handling entities and bundles
		* How to attack Scholar problems
	* [Security](https://github.com/islandora-interest-groups/Islandora-Security-Interest-Group/blob/master/meetings/2017-02-01.md)
	* [Claw Updates]
		* Jonathan Green picking up tickets
		* Mentoring
			* Being more explicit about a newbie tickets and how to get some help to work on those tickets
			* Seeing success with that
* Islandora Camps / Con Updates
	* [Workshop Schedule](http://islandora.ca/camps/conference2017/islandoracon-workshops)
		* People voted on topics and then we identified people to do those.
	* Last Day 
		* Longer workshops
		* Interest Group Meetings
	* Heated Debate about [Logos](https://docs.google.com/document/d/1CpHQnryreLeq1G-oyH3utIKeIrFYtTI3vfMIiqlb8lg/edit)
	* Registration picking up
	* Hackfest numbers our low right now
		* Hackfest / Doc style format
		* Not just a devleopers hackfest
		* Found this works well
		* Maybe CLAW content as well
		* Diego would like to be involved as well
		* JoAnna DiPasquale will be a consultant on doing the Hackfest / Doc style format
	* [Accomodations](http://islandora.ca/camps/conference2017/accommodations)
	* [Travel](http://islandora.ca/camps/conference2017/travel)
* Roundtable
	* Bryan Brown
		* Nothing to report
	* Carrell
		* Nothing to report
	* Danny
		* Nothing to report
	* David
		* Fedora 4.7.1 release
		* Moving towards a true semantic versioning model
		* Trying to communicate that moving from Fedora 4 to 5 would not be as monumental as 3 to 4.
		* Announcements coming
		* Trying to move brand from Fedora 4 to Fedora
		* [Fedora API Specification](http://fedora.info/spec/)
		* [Cavendish](https://github.com/cavendish-ldp)
		* [Trellis](LDP)
		* [Derby](https://github.com/fcrepo4-labs/derby)
	* Diego
		* Getting used to the role of release manager
	* Gabriella
		* Preparing upgrade to 1.8
		* Working on integrating Omeka ontop of Islandora
	* Jordan
		* Nothing to report
	* Nick
		* Nothing to report
	* Will
		* Nothing to report
	* Melissa
		* Nothing to report

## Next meeting: Feb 17th
* Chair: Mark Baggett
* Notes: Don Moses
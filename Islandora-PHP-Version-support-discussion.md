## Introduction

This group is to help flesh out the discussion around PHP support

## Attendees
* Danny Lamb
* Diego Pino
* Cary Gordon
* Bryan Brown
* Jared Whiklo
* Jonathan Green
* Paul Cummins
* Jordan Dukart


## Agenda

1. https://www.drupal.org/docs/7/system-requirements/php

##  Minutes

1. The result of this group is to be formalized and enshrined to ensure a standard application. This will be passed along to Roadmap group and also report back to the Committers Call.

   Split between what we are supporting and what we are testing. One of the issues we are testing many very similar PHP versions and quite a few tests. Only distributing one vagrant machine in the end.

Cary: Is there any reason to support a lot of back versions? Cherry Hill hosts on one VM which shares one version of PHP. What is the justification.

Paul: U of Tennesee and don't have the money to compile and set up so use what is in the OS. We are not a small institution and there are smaller ones.

Cary: Most run this on Ubuntu, as it is easiest.

Paul: We have a site license for Redhat, and run everything on it. We can pull in other repos, but other smaller institutions are far more limited in what they can do. Raising the version of PHP in 14.04, which would be a custom repo.

Jared: We run RHEL and use SCEL. Perhaps giving people some instructions around how to upgrade their PHP within their existing stack. Then we can say we have tried.

Jon: Don't you need to pull from other repos to run.

Jared: I did pull from an external repository to install a newer version of PHP, but I think it could come from SCEL.

Danny: What is the problem of pulling from an external repository. This seems to be a serious issue to admins, but what is the problem.

Cary: This is normally a single box, not running a bunch. It seems we have a small, microscopic organization.

Jon: We do want to support.



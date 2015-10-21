Nothing is more frustrating than taking the time to report an issue to a project and then watching the issue seemingly "just sit there".  The purpose of this wiki is to discuss the expectations interested parties should have in regards to reported issues.  

Also keep in mind that Hibernate is a huge Open Source project (multiple projects, really) and yet an amazingly small development team, which has certain [implications](https://github.com/hibernate/hibernate-orm/wiki/Huge-Project,-Small-Team)    

The expectations vary based on the issue type to a large degree...

# Bug reports

In general we expect that bug reports are accompanied by an attached test reproducing the reported bug.  We prefer tests follow the [SSCCE](http://sscce.org/) guidelines.  If a bug report does not have an attached test, expect the report to be moved into the "Awaiting Test Case" status.  That is in indication to the community and to the developers that this bug report does not have an associated test.  

We also expect that incoming bug reports are verified against the most recent major version (for the reasons outlined in the "Huge Project, Small Team" wiki).  If not, the report may either be rejected or the reporter asked to verify it using the most recent version.

Missing a test, a non-SSCCE test, not verified against the current major version all deduct from the likelihood that the report is handled in short fashion.  You can also add to this likelihood.  Doing a lot of code digging or even submitting a pull request increase this likelihood.

Ideally every incoming bug report is either scheduled or rejected in short order (aside from the cases of asking for a test case or for current major version verification).  In fact this is the purpose of a "triage" meeting that the ORM developer do (roughly) once a week.  Occasionally a backlog builds up for various reasons and requires a bulk cleanup; these tend to be very rare occurrences.  <see clean up link>

Votes do play a part in prioritizing bug reports, but not the the degree that votes affect feature requests...

# Feature/Enhancement requests 

The main driver for feature requests are votes.  In principle, feature requests which do not receive enough votes will be rejected.  There is no hard-and-fast rule for how long we will wait before rejecting feature requests that do not garner enough votes, nor even for how many votes constitute "enough".  

A quality implementation of the requested feature as a patch or pull request helps increase the likelihood of a feature request being accepted assuming the requested feature is deemed "worthwhile".  The best way to gauge whether the requested feature is worthwhile is to start a discussion on the hibernate-dev mailing list.


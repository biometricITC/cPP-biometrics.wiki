== Agenda

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2023-07-11

Call started at 10:02am EDT

== Attendees

* Brian Wood
* Greg Fiumara
* Greg Ott
* Naruki Kai
* Quang Huy Nguyen
* Clare Parran
* Jim Arnold
* Scott Chapman

== Record of Decisions
* None

== Action Items
* Huy will send some suggested text to Brian for the PADv2 plan
* Brian will create a PDF (with Huy's update) to be sent out to request assistance in the project

== Minutes
The call started with a quick review of the task list. Brian stated that once the PADv2 project gets started he will update the task list to break out the individual actions.

The call then moved on to a review of the https://github.com/biometricITC/cPP-biometrics/blob/PADv2-plan/PADv2/project%20plan.adoc[PADv2 Development Plan] and the https://github.com/biometricITC/cPP-biometrics/pull/414[pull request] that Brian had made for it.

It wasn't clear what Brian meant by stating that access to the repo was by members of the iTC, whether that meant only vendors (where the statement was located) or all. This was rewritten to be clear that all access was expected to be by members. Clare asked how that would work for say NIAP, where multiple people would need access. Brian stated that the expectation he has is that a single person would be a member and could download the information and then provide access to the rest of the organization (such as NIAP). This would limit the number of people who needs to be included, but is still a requirement to be a member of this group. 

Brian stated that the access control here was a concern initially, but it was felt that due to the low nature of the attacks, it was OK for them to be public. As the next set will be of higher attack potential, this would be more of a problem and so it would seem likely that NIAP (and other schemes) would be accepting of restricting access. There was a question about researcher access since they could use this for publication of a paper. The expectation in this case is that the specific details would not be provided subject to standard best practice to not provide detailed attack information. As they would need to be members, this should be made clear when they join

Brian also stated that the meeting notes and agendas for this project would be maintained within the repository, and discussions would be limited to those members of the project (such that not everyone in the iTC necessarily has access). 

The next major topic of review was what the levels should be. Huy pointed out that EUCC does not seem to match up with the BSI definitions (though this isn't yet clear since EUCC isn't published fully at this point), and so we should not necessarily push for higher requirements than are needed. Brian pointed out that the second part of the project, after determining how to best map the attack potential for the attacks, that the determination of the proper level of security definitions would be done. Huy felt that there should be some changes to the text and will send them to Brian for integration. Everyone agreed that we need to define what we are going to test to, and that we need to determine what the levels should be, and the specific details about that would be part of the project.

The edits from Brian were then merged into the branch from Naruki. After merging in the changes from Huy, Brian will create a PDF from this to be used to send out to the various groups we are asking for assistance from. This should go out by the end of the week.

The next call will discuss some of the mechanics on getting the repo set up and the way to handle access and how to do the work.

The call ended at 10:46am EDT.
Agenda:

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2020-04-09

Call started at 10 am EDT

**Attendees**

* Brian Wood
* Fiona Pattinson
* Naruki Kai
* Clare Olin
* Greg Fiumara
* Stephen Mueller

**Record of Decisions**
* None

**Action Items**
* Brian will work on updating the BIOSD with the changes to the Attack Potential table and the source of the update
* Fiona will review the PP-Config for GPOS and Brian's updates
* Brian will put together initial docs for the Interpretation Team to share

**Minutes**

The call started with a quick review of the Task List. It was noted that the Face and Eye toolboxes are basically done at this point and will be marked closed.

Brian passed on the current state of NIAP (closed) to let everyone outside the US know, but also to point out that this could further delay the fingerprint toolbox. It could also provide an opportunity on the MDF update, but that is not clear yet.

The next topic was [PR #271](https://github.com/biometricITC/cPP-biometrics/pull/271) about the PP-Config for the GPOS. There was some review of the changes suggested by Fiona, who will further review them to make sure they were taken care of. Brian has requested everyone think about the GPOS integration further to try to make sure we don't need to change anything in the SEE definitions in the PP-Module, or if changes are needed, that they be made now and not later so the PP-Module would be ready for integration to the GPOS in the future more easily.

The group then reviewed the Issue [#272](https://github.com/biometricITC/cPP-biometrics/issues/272) about the Attack Potential table. The first topic on this issue was whether there should be some reference as to where the numbers for the table come from since it is not the same as the CEM. Brian felt that having a table that is not matched with the CEM, but with no information about how the numbers were determined would leave the iTC open to rejection of the table by the schemes. It was agreed that a reference should be placed to the BEATS project and our own expertise in how the table is set.

The second topic on [#272](https://github.com/biometricITC/cPP-biometrics/issues/272) was about Naruki's proposed changes to the Window of Opportunity to the biometric characteristic (this was mislabeled in his request as to the TOE). The group agreed that this is likely to solve some of our issues and that the calculations seem to make sense in terms of the numbers, but also about how the descriptions would be different than the stock labels in the table itself. A pull request will be created to implement both the suggested changes in the BIOSD.

The Issue [#273](https://github.com/biometricITC/cPP-biometrics/issues/273) was only briefly reviewed as the question is related to [#272](https://github.com/biometricITC/cPP-biometrics/issues/272) and was covered there.

Brian then did a quick run through of the Eye toolbox to see if anyone had any questions or concerns about missing tests. At this point there were no additional attacks proposed by the group.

Brian then reviewed the IT process again, to see if there were any further thoughts or questions about it. Brian proposed that the IT membership be small, as far as who is actually responsible for handling the incoming requests, but that the issues would be handled normally within the whole group since the iTC membership is small.

Brian will put together some documents on this for review with the goal of having this established by the end of May (just to provide some extra time, but as close to the PP-Module publication as possible).


The next scheduled call for April 23 will be at the normal time.

The call ended at 10:46am EDT.
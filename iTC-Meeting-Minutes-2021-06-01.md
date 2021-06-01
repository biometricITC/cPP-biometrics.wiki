# Agenda:

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2021-06-01

Call started at 10:00 am EDT

## Attendees

* Brian Wood
* Naruki Kai
* Clare Olin
* Greg Fiumara
* Greg Ott
* Jon Rolf

## Record of Decisions
* None

## Action Items
* Brian will reach out to NIAP on some further opinions on the FAR/FRR values (confidence and FRR rate)
* Brian and Naruki will review the GP TEE Biometrics PP-Module for what may be used for defining the sensor security

## Minutes

A quick review of the Task List. There were no changes.

There were no status updates at this time.

The call then moved to the v1.1 PP-Module updates.

The first discussion was on [PR #320](https://github.com/biometricITC/cPP-biometrics/pull/320). There were no updates to this (expected before the next call). 

The next topic was a review of [PR #327](https://github.com/biometricITC/cPP-biometrics/pull/327) to complete the BMD additions to the documents. This was reviewed and discussed. The main question had been about the level of detail that was expected in the BMD. Brian pointed out that the BMD is just a document that won't be publicly released but which would be reviewed by the lab, and so would still have to have all the expected information needed to pass an evaluation. A typo was pointed out (corrected by Greg F during the call) and approved to be merged. 

The next topic was a discussion of how to handle [Issue #324](https://github.com/biometricITC/cPP-biometrics/issues/324) using either [PR #329](https://github.com/biometricITC/cPP-biometrics/pull/329) or [PR #330](https://github.com/biometricITC/cPP-biometrics/pull/330). Brian explained that the purpose of the two pull requests was to provide an actual proposed set of changes for two ways to resolve the issue, either by adding the FTP_TRP.1 Trusted Path requirement or by expanding the FDP_BDP_EXT.1 with another requirement to cover the transmission of the captured biometric, and so only one of these needs to be merged, based on what the group feels is the best option to move forward. Brian pointed out he had a slight preference for the FDP_BDP_EXT.1 as he thought that this would be a little easier to handle. The group did not have a consensus on the choice at this time, but would review and comment before the next call.

The last discussion was centered on the [FAR minimum value](https://github.com/biometricITC/cPP-biometrics/issues/331) and the related confidence interval and FRR values. After discussion of the points, it was agreed that the proposal by Naruki to add specify both a minimum FAR (1:10K) and FRR (5:100) values as well as a confidence interval (80% or higher). This provides a minimum threshold while allowing vendors to choose to go higher as desired. It was thought that an application note pointing out that the ISO rule of 3 uses a 95% confidence interval would be useful in the requirement. This was added to the [Issue #306](https://github.com/biometricITC/cPP-biometrics/issues/306). After this [Issue #331](https://github.com/biometricITC/cPP-biometrics/issues/331) was closed.

Brian noted that the two remaining open issues could be started on at this point as there is unlikely to be any remaining large conflicts between those updates and the ongoing pull requests that remain. Brian said he would likely start on them soon, and would coordinate with Naruki on updates for the rest of the iTC to review.

The call ended at 10:53am EST.
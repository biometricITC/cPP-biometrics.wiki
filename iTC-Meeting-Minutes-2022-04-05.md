== Agenda

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2022-04-05
Call started at 10:04am EDT

== Attendees

* Brian Wood
* Clare Parran
* Greg Ott
* Greg Fiumara

== Record of Decisions
* None

== Action Items
* Brian will work on updating the CMFA diagram

== Minutes
The call started with a review of the task list. The work is progressing, but some dates are slipping a little.

The call then moved to discuss the last changes to https://github.com/biometricITC/cPP-CMFA/pull/15[PR #15]. After a quick review the changes were merged into the draft. https://github.com/biometricITC/cPP-CMFA/pull/16[PR #16] was similarly reviewed quickly and merged.

The call then moved to a discussion of the types of SFRs that would be needed in the draft. The discussion was recorded in https://github.com/biometricITC/cPP-CMFA/issues/19[Issue #19] to track the specific thoughts on each category.

Privacy is thought to not be needed under the expectation that FDP_ACC/FDP_ACF will manage access to CMFA data and ensure it is protected, though specific privacy requirements may still be needed.

Another point was where the definition of the input trust score should be defined. It was pointed out that it could be in FDP_IFC/FDP_IFF as part of the flow control policy for the input, or part of an FIA quality metric, or via FPT (some sort of extended requirement, with the idea being that it is protecting itself by ensuring the trust of the inputs).

Brian didn't think the FTP category was likely to be needed or useful given how it is usually defined.

The discussion will continue on the next call, along with a review against the ESR.

The call ended at 10:59am EDT.
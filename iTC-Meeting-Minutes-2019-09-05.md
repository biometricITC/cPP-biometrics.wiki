Agenda:

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2019-09-05

Call started at 10am EDT

**Attendees**

* Brian Wood
* Fiona Pattinson
* Naruki Kai

**Record of Decisions**
* None on this call

**Action Items**
* Brian Wood will create an issue with an updated list for Face based on the discussions on the call
* Brian Wood will look to create new PRs to move MDFPP consistency arguments from the PP-Module to the PP-Config

**Minutes**

The call started with a quick review of the task list (no changes).

The first topic of discussion was to review the proposed ESR update from Naruki. The changes in the document were discussed. The changes were thought to be good and implements [#186](https://github.com/biometricITC/cPP-biometrics/issues/186). Naruki will send this to the scheme representatives as well as NIAP and BSI.

The main topic of the call was a discussion of TB Issue [#16](https://github.com/biometricITC/cPP-toolboxes/issues/16) and how to handle the Face toolbox with 2D and 3D sensors. After a review of the description from Brian, a discussion of the comments from Naruki (and Brian) followed.

It was agreed that test category #1 would be removed as these tests are covered by the #2 and #4 test categories. The discussion then moved to the 3D printed head and whether this should be considered in scope. Brian pointed out that this had been added by Stephanie at one point for 3D testing, so he was not sure this should be removed. Fiona brought up whether we should limit to 3D printing, since things like model heads (doll, mannequin, etc) could be used instead, as well as something like a clay model. Brian said he would work on an updated proposed list that would likely remove the printing and adjust to add in the others where applicable.

The second part of this was whether the sliding range should be used or if all sensors should use all tests. Naruki thought that the 2D sensor should use all the tests, but Brian pointed out that this may mean 2D sensors are subjected to attacks that are higher than what they are designed to resist (he wasn't sure, but the concern was that this could lead to no 2D sensor being able to pass). Brian pointed out that if the 2D needs to test to all, then it should just be a single set for any sensor (so it doesn't matter 2D or 3D). To a question from Fiona, Brian pointed out that the reason for the slide was to drop tests that seemed unlikely to produce reasonable results (i.e. a 3D camera may always fail on a flat surface like a screen or simple photo, so why do a lot of testing there), in a balance of cost/time for the vendor/lab.

The future discussion on this thread will be focused on whether or not to have the sliding list.

The next topic was a quick review of TB PR [#13](https://github.com/biometricITC/cPP-toolboxes/pull/13). No decision on merging this was made, though it was discussed that maybe the mention of using the toolbox as the basis for AVA_VAN could just be removed completely (since it is likely that this would be understood).

The last topic was [#187](https://github.com/biometricITC/cPP-biometrics/issues/187) about whether the MDFPP consistency arguments should be removed from the PP-Module and placed into the PP-Configuration. It was agreed that this is something that makes sense and probably should be done. Based on timing, Brian will open a PR for this (probably after the ICCC, though it could be before).

The next call will be in 2 weeks at the normal time.

The call ended at 11:00am EDT.
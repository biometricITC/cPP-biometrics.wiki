# Agenda:

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2021-06-15

Call started at 10:00 am EDT

## Attendees

* Brian Wood
* Naruki Kai
* Greg Ott
* Fiona Pattinson

## Record of Decisions
* None

## Action Items
* Brian will work on updating the needed pull requests

## Minutes

A quick review of the Task List. There were no changes.

There were no status updates at this time.

The call then moved to the v1.1 PP-Module updates.

The first discussion was on [PR #344](https://github.com/biometricITC/cPP-biometrics/pull/344). Brian reviewed the changes related to how the evaluator should create low quality samples. This update points the evaluator to public papers on biometric sample quality first, and then if there is no success with those samples, to then ask the vendor for assistance. The text was also updated to explicitly require the evaluator to specify what papers they used as reference for the sample quality. The other update in this PR was the addition of a paper about vascular sample quality. This PR is being left open while Naruki checks with Japanese vendors to see if there are other papers for vein that should be listed.

The next topic was a review of [PR #345](https://github.com/biometricITC/cPP-biometrics/pull/345) about adding new artefact types to the toolbox for testing. The discussion largely focused on [Issue #342](https://github.com/biometricITC/cPP-biometrics/issues/342) and how new artefact types can/should be added and used by an evaluator. Brian's concern is that the way it is currently written a new evaluation could actually be passed with a new artefact type that has not been reviewed by the iTC at all, and there isn't any specific requirement that the artefact be added to the toolbox, either. The counter concern was that not being able to add new types could make the tests out of date (though it was agreed that likely there are not going to be too many new artefacts beyond what we have in our toolboxes at this time).

Brian suggested taking this text out and adding it to the toolbox update document that specifies how to add new artefacts and providing a process that would allow for more rapid addition since the current documentation states 3-5 months to add a new artefact type. The idea would be that a "Toolbox IT" group could provide a quick review of 4-6 weeks of a submitted set of steps that could be used as a v1.0 for the evaluation, and then after the evaluation the process could continue to see if there are further updates needed (that could be published as a 2.0), but which would take the new artefact through the full set of approvals beyond the provisional approval by the "Toolbox IT". 

It was discussed how this would work in practice, and Brian stated that it should be possible to still add a new artefact at any time, by the vendor, lab or scheme, and be used provisionally as v1.0, while waiting for full approval by the iTC. It was also pointed out that a requirement of this is that the new artefact MUST be added to the toolbox set, so tests to vendor-specific artefacts are not allowed. Also, once the provisional 1.0 version is published, new evaluations using the same modality must also use the new artefacts as they will be part of the toolbox.

Brian said he would take the section on the steps out of the BIOSD and place it into a new document (or in an existing one) related to the toolbox update process so the SD would point to that for adding something new. Brian will update the PR for this change.

The next topic discussed was [Issue #340](https://github.com/biometricITC/cPP-biometrics/issues/340) about the file list and crypto. It was agreed on the call that this section could be removed (likely with some edits) since the specific topics covered here are now handled by FPT_KST_EXT.1 in the MDF and the tests are not needed in the BIO-PPM.

The next topic was [Issue #343](https://github.com/biometricITC/cPP-biometrics/issues/343) about updating the PAD requirements to specify an IAPAR value that will be acceptable. There were questions about how the values should be presented, given that Android has some levels of 7% and below and then 7-20%, and whether these should be used or not. The proposal from Brian is to use 15% as the highest allowed value, but to write it as an assignment along the lines of "a value no higher than 15%" so the vendor could claim as low as they would like, but no higher than the 15%. This also would match with the FIDO biometric requirements that they have recently updated to (no published yet). Greg raised the question of how we would handle multiple modalities in the same ST, and Brian stated that the vendor could iterate the SFRs for each modality (and even not use it for some since the SFR is optional). There was agreement that this should work and that referencing the ISO specs should be fine. 

The last discussion was again about strict guidance. Brian reviewed his proposed method for satisfying the NIAP change. The group thought this should work and so the pull request can be made with this direction.

Brian reminded everyone that all pull requests for the PPM and SD are due by the 25th for review on the next call.

The call ended at 11:03am EST.
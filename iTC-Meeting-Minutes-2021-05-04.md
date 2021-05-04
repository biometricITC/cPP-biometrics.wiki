# Agenda:

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2021-05-04

Call started at 10:00 am EDT

## Attendees

* Brian Wood
* Jon Rolf
* Naruki Kai
* Clare Olin
* Greg Fiumara
* Greg Ott

## Record of Decisions
* None

## Action Items
* Brian will finish the publication information for the CMFA ESR and generate the pull request for the final package
* Brian will create a short slide deck for the CCDB update that will mention the fingerprint toolbox, v1.1 and the CMFA (with most time on the CMFA)

## Minutes

A quick review of the Task List. Brian noted that there were no updates at this time.

Brian then announced that the CMFA ESR had been approved for publication. The vote spreadsheet has been uploaded to the OnlyOffice site in the Biometrics project. There were no votes against the publication. He will finish the document (date/version) and generate a pull request for publication.

Brian then noted that he would talk about this, the fingerprint toolbox and the v1.1 updates during the CCDB joint meetings next week. He will send out some draft slides for review this week.

Brian noted that the fingerprint toolbox review period ends on Friday and that so far no comments had been submitted. If this remains the case, he will try to publish the toolbox prior to the CCDB meeting.

The call then moved to the v1.1 PP-Module updates.

The first topic was [#324](https://github.com/biometricITC/cPP-biometrics/pull/324) about creating a new requirement for protection of data from the sensor to the biometric engine. This had been assumed to be handled via the MDF, but with the requirement changes and the SEE edits, this is no longer so clear, and probably needs its own requirement. Generally this was accepted, but there is not yet agreement on what the requirement should be. An action item for everyone between now and the next call was to consider what the requirement should be and how it would be verified as part of the SD.

The next topic was [PR #318](https://github.com/biometricITC/cPP-biometrics/pull/318) that was focused on edits for quality metrics. Greg F. had suggested several additional changes to the SFRs that were accepted along with the changes for the BMD and some other edits. Some additional BMD changes are going to be added to [#325](https://github.com/biometricITC/cPP-biometrics/issues/325). Also, it was determined that some of the edits about defining the quality metrics needs work and is actually part of [#310](https://github.com/biometricITC/cPP-biometrics/issues/310) for strict guidance and will be handled then. This was merged during the call.

The next topic was [PR #320](https://github.com/biometricITC/cPP-biometrics/pull/320) on the FAR/FRR values. The text change to remove "target" was agreed to, but more time is needed to investigate the minimum values to be specified. Brian had also asked NIAP if they could provide an answer to what they would want to see, and they should have something before the next call (when Naruki expects to have an update to this PR ready for review). 

The last topic was [PR #317](https://github.com/biometricITC/cPP-biometrics/pull/317) about removing FDP_BDP_EXT.1/2 for FDP_KST_EXT.1/2. Some last edits were reviewed/approved on the call and then the pull request was merged.

The call ended with a call to review [#324](https://github.com/biometricITC/cPP-biometrics/pull/324) for the next call.

The call ended at 10:51am EST.
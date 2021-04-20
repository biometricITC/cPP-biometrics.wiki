# Agenda:

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2021-04-20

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
* Brian will send out the ballot for approving the CMFA ESR

## Minutes

A quick review of the Task List. Brian noted that there were no updates at this time.

Brian then stated that no comments had been received for either the CMFA proposal sent out to the iTC or on the fingerprint toolbox to this point.

The group then reviewed the proposed ballot that Brian created in Google Forms about approving the CMFA ESR. This will be sent out as an email with the same content, and members can vote either by email or by the form (everything will be tracked in the form spreadsheet). Brian will send this out today to start the 2 week voting period.

The call then moved to the PP-Module updates.

The first topic reviewed was whether to update to "base PP" or "Base-PP" to be consistent. Everyone agreed that "Base-PP" would be fine and since that is the current CC 3.1R5 term, makes sense to use. Brian stated he would create a PR for this once more of the open requests have been merged.

The first topic was [#318](https://github.com/biometricITC/cPP-biometrics/pull/318) about adding some more explicit requirements to the quality metric. More review of this PR is needed given the question about how to handle the metrics. It was agreed that an application note needs to be added to explain what the internal quality metric means and how it should be described.

Additionally from this topic, was a question about how to handle confidential information. As the description of the metric is expected to be part of the TSS, but may contain proprietary information, Naruki asked how this could be protected since vendors will be unlikely to want to release such information. Brian proposed that a new Issue/PR be created to describe a document similar to the Key Management Document (KMD) in the File Encryption PP-Module from NIAP, and to note the SFRs where this could be used for protecting some information (but not all). Brian will create the issue to start this update.

The next topic was [#319](https://github.com/biometricITC/cPP-biometrics/pull/319) about removing an open assignment for biometric modalities. This was approved and merged.

Pull Request [#320](https://github.com/biometricITC/cPP-biometrics/pull/320) about adding minimum values for FAR/FRR was next. This topic will undergo more review as Naruki and Greg F review NIST SP 800-63 draft docs about what NIST is saying for minimum requirements. It was pointed out that FIDO is using 1:10K and 5%, and that these values are probably OK for this as well. This should be updated by the next call with additional edits or comments.

The next two topics [#322](https://github.com/biometricITC/cPP-biometrics/pull/322) and [#321](https://github.com/biometricITC/cPP-biometrics/pull/321) were quickly reviewed and merged.

The last pull request, [#317](https://github.com/biometricITC/cPP-biometrics/pull/317) was then reviewed. This needs more review time before approving the changes (a few small edits that are needed were found during the review) and will be discussed in more detail on the next call.

The last brief topic was a discussion of [#310](https://github.com/biometricITC/cPP-biometrics/issues/310) for strict guidance. Brian said that he thinks in part that the problem here is that the expectations for content are set in the SD and not the PP-Module, so a vendor doesn't have ready guidance about what to write. He did say that he thinks this will cover a number of SFRs and so should be handled after the current issues are all closed to make one longer look over the document to handle this topic.

The call ended at 11:00am EST.
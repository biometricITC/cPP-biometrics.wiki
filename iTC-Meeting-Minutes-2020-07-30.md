Agenda:

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2020-07-30

Call started at 10:00 am EDT

**Attendees**

* Brian Wood
* Naruki Kai
* Clare Olin
* Liz Louis
* Fiona Pattinson

**Record of Decisions**
* The Master branch will be reverted to the v1.0 version, and the Interpretation branch will have the date updated and be the consolidated version that will have all TDs included

**Action Items**
* Brian will create a document for review about the versioning that will be used between branches for review

**Minutes**

The call started with a quick review of the Task List. The Task List at this point is complete except for the fingerprint toolbox. The Task List will get new updates based on the public review status and the proposal (if accepted).

Brian stated there was no update from NIAP yet about updating the CC Portal for the iTC page and listing the SD as ready for review. It isn't clear when this will occur at this time.

Brian then reviewed the first TD, BIO0001 that was approved unanimously. This was posted on the BIO-iTC homepage under a new link for TDs. There were several questions that came up regarding how to handle the final publication that arose while the TD was being published.

* Should the master branch be updated with the TD?
* Should a new version of the published document be created with the TD incorporated or should it be left to the consumer of the PP to make the changes?
* Should the version table be updated for each TD?

There were two main proposals for how to handle this. The first was to push the TD all the way to the master branch and update all the documents. It was felt this could cause some confusion since the main document would then be updated potentially frequently. It also was unclear exactly clear about updating the version and date to be clear about the changes since changing the document without those updates would make it unclear how to determine which version you have. The second proposal was to leave the master as the current X.Y release only, and leave the Interpretation branch to the current X.Y.Z as being the most current. This would include version/date updates. To make it easier for consumers, a TD-incorporated document would be published in addition to the main X.Y version so the current latest version could be accessed more readily.

The second proposal using the Interpretation branch was agreed to be the best solution. Brian will revert the master branch back from the TD pull request and then publish a consolidated document from the Interpretation branch with the updated date/version information included. It was also decided that the version table would only be updated for X.Y releases as the TDs would provide tracking of changes for the X.Y.Z releases. Brian will update the website with this once the date/version edit has been approved for the TD in the Interpretation branch.

Brian will create a document for review under the Administration repository about the versioning process that will be used, and once approved will place this on the website for easy public access to understand what the different releases are.

The next topic was a quick note that Greg F. had started a thorough review of the toolboxes and had been providing a number of Issues and PRs for review. These will be discussed in GitHub and Brian will review open ones for what may need a call to review and close for the next call.

The last topic was a review of the CMFA proposal document. Brian presented the document for review and discussed the background and logic in the proposal. There were several questions:

* Naruki asked if there were any products on the market which do this today
** Brian responded that there wasn't anything that did the full set that he knew of. The closest he could point to was the Android SmartLock function which generally only uses one feature while CMFA is meant to use multiple in concert at once
* Liz asked about spoofing and how this should be handled
** Brian responded that this is a concern, and likely would lead to some sort of PAD for the sensors, though the details are unclear at the moment. 
** Brian further pointed out that quality is a key factor, and that likely there would be different types of quality for any factor depending on how it was being used. His main example was of using Wi-Fi, pointing out that using a connection with EAP-TLS and certificates would be difficult to spoof, while looking for an available Starbucks hotspot would be easy, and that this should be taken into account. He suggested that requirements should require the vendor to describe the quality such that it would be testable.
* Another point was how to ensure the trustworthiness of the score calculations
** Brian stated that it may be necessary for the PP to specify some level of points to qualify the scoring, with the points determined by the trustworthiness of the factor being used. For example the EAP-TLS Wi-Fi would score high, while the hotspot would be low, and that the vendor would have to show enough points were being provided for the score to be trusted (he used a Passport application process as the example here). This was not intended to show how to score the factors, just how to determine what and how many were needed (with a suggestion of maybe at least 3 were necessary, but not certain).
* Liz brought up a question of the insider attack, where the conditions are met for the device to be unlocked and someone takes it for the short period where this is the case (i.e. someone walks to the edge of BT range so it is still unlocked, but the device is out of site of the user). This could also happen at home (family member picks up the device).
** Brian stated that this would likely be handled by the environment assumptions (i.e. the user doesn't leave the device alone, or no bad insiders, something like that). He also thought the home part may not be as much a concern as the enterprise would be likely to limit where this is applicable (i.e. using specific locations or Wi-Fi as markers, so the at home time is "normal" without CMFA). 

As the call ended, Brian quickly ran through the actual proposal portion of the document (second half). This will be the first agenda item on the next call to continue the discussion. Naruki asked if it was OK to send this to people outside the iTC, and Brian stated yes, to gather feedback on the proposal. Claire asked if Brian will reach out to NIAP, and he said he would do so after the call.

The next call will be on August 13.

The call ended at 11:05am EDT.
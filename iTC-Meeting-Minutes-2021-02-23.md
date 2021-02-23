# Agenda:

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2021-02-23

Call started at 10:00 am EST

## Attendees

* Brian Wood
* Greg Ott
* Naruki Kai
* Clare Olin
* Jon Rolf
* Greg Fiumara

## Record of Decisions
* A notice will be sent out for a short review period for the Moldable Plastic mold using the remaining time from the 60 day review period

## Action Items
* Brian will make edits in [PR #69](https://github.com/biometricITC/Fingerprint-Toolbox/pull/69) for review and approval

## Minutes

A quick review of the Task List. There were no updates. 

Brian stated that Cybersecurity Malaysia had provided the requested materials for the moldable plastic. He created a pull request for this to review. Brian also provided an update from NIAP that v3.3 of the MDFPP should start in April, and this version should be focused on supporting the BIO-PPM.

The discussion then moved to the review of the Fingerprint toolbox open PRs.

The first topic was a review of the [Moldable Plastics](https://github.com/biometricITC/Fingerprint-Toolbox/pull/73) attack (and corresponding edit to the inventory). This PR had been approved and there were no further comments so it was merged.

The next topic was a review of [PR #69](https://github.com/biometricITC/Fingerprint-Toolbox/pull/69). The first question was about the inclusion of the water filter with the gelatin cast. The list was written based on showing all the tools needed to create the cast material and use it, but it wasn't clear this was the case, and the water filter is only needed during the creation of the cast material, not the cast itself.

This discussion led to a few changes to be made to the attacks and the overview document. The attacks would only show the materials/tools needed specifically in the attack (i.e. to create the cast), and not the materials needed to create the cast material itself. This should make the steps a little easier to read overall.

The concern Brian had about this change was about whether someone would know how to read the docs correctly with the different pieces split in separate docs. The conclusion was to add some text into the overview document about how to use the inventory and attacks docs to create the casts. Brian will update the PR with these edits for review this week. The goal is to merge the PR by the end of the month.

The next topic of discussion was the next step in the public review given the new moldable plastics attacks. Brian proposed 3 ways forward:

- Put the entire update through full Public Review #2
- Put the first three molds to Proposed Draft and Moldable plastics to Public Review #1 (so the moldable plastics would be added after the toolbox is released)
- Put the entire toolbox to Proposed Draft

The first and third would approve all the attacks at the same time, while the middle proposal would delay the approval of moldable plastics by roughly 3.5 months. There was a general preference for moving forward without splitting the new attack out to be added later. Brian then proposed making an explicit call over the next 30 days (basically March) that is the second half of the Public Review Draft 1 Update period for review of the moldable plastics updates. After a review of any comments from that review, the entire set would be moved to Proposed Draft. This would keep the timeframe roughly on track for completion in April/May while still providing an explicit call to review the moldable plastic updates.

Once [PR #69](https://github.com/biometricITC/Fingerprint-Toolbox/pull/69) has been merged Brian will post the call for review.

The last 10 minutes of the call turned to CMFA. [PR #34](https://github.com/biometricITC/Administration/pull/34) was reviewed and discussed. One edit was agreed to in the CMFA boundary description. A second comment is to discuss further how to handle learning behavior CMFA as an optional ESR. There was concern about forcing certain functions (like updating biometric data dynamically as being a CMFA requirement). This will be discussed further.

The call ended at 11:05am EST.
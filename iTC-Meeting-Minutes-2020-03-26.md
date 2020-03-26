Agenda:

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2020-03-26

Call started at 10 am EDT

**Attendees**

* Brian Wood
* Fiona Pattinson
* Naruki Kai
* Clare Olin
* Greg Fiumara
* Albert Martorell
* Stephen Mueller

**Record of Decisions**
* None

**Action Items**
* Brian will work on completing the update/move of the Eye Toolbox
* Review the PP-Config for GPOS and how the SEE requirements could be met (probably by some sort of vendor assertion that shows separation)
* Review the Interpretation Team flows to discuss the setup for the group
* Review the [Face toolbox](https://github.com/biometricITC/Face-Toolbox) updates

**Minutes**

The call started with a quick review of the Task List. It was noted that the Face toolbox had been moved but that the Eye had not been completed yet.

Brian provided an update on his communications with NIAP about possibly delaying the MDFPP update so it could incorporate the PP-Module. NIAP does not have dates on when everything will be completed given the remote work scheduling, but didn't seem likely to do so with the next update. Fiona asked whether we would be able to get agreement to issue a PP-Config that would work with the current MDFPP iteration and allow for the use of either set of biometric requirements. Brian thought this could be possible (thinking after points to probably needing to have a proposed PP-Config draft to show what we would be talking about).

[PR #270](https://github.com/biometricITC/cPP-biometrics/pull/270) was then reviewed. This was accepted on the call and merged to be ready for the next update after the comment period.

The next topic was [PR #271](https://github.com/biometricITC/cPP-biometrics/pull/271) for the proposed PP-Configuration with GPOS. Brian reviewed the overall document, pointing out the problems with the PP_Module requirements for an SEE in that the GPOS evaluation does not have any such requirements. He proposed that maybe the way to approach it is to require the biometric system to be self-contained, providing only a pass/fail result to the OS, but otherwise maintaining all functionality within its own boundaries. The iTC will think about this and comment. The concern is that if a change needs to be made to the PP-Module, it could delay publication.

Brian then went through a review of the new Face Toolbox repository. The 2D and 3D documents were combined into one, with the result being a single repository showing everything as one set. Brian stated he would work on the Eye to follow this soon.

The last topic for discussion was about the need to consider how to setup the interpretation team for the iTC. Brian highlighted the two links included in the agenda and how he sees the process as working in the iTC. Some of the main points brought up related to this were:
* How many members should the IT have given the small iTC membership?
  * Should the entire iTC be members?
  * What should be the voting requirements for IT approvals? (Brian pointed out that he expected to enforce these via GitHub approvals on the pull request to the interpretation branch)
* What happens if an IT member is submitting the request, does that impact the voting at all?
* How could someone submit a request if they are not in GitHub (Brian pointed out we could provide a text template and say to email it to the main mailing address for the iTC)?

The goal for the iTC would be to have agreement on the IT process (Brian would setup the projects, labels and branches) in April so this would be ready when the PP-Module is published.

The next scheduled call for April 9 will be at the normal time.

The call ended at 10:59 am EDT.
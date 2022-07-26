== Agenda

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2022-07-26
Call started at 10:02am EDT

== Attendees

* Brian Wood
* Greg Fiumara
* Naruki Kai
* Jim Arnold

== Record of Decisions
* None

== Action Items
* Brian will update pull requests for the biometric modalities
* Brian will package the current updates for iTC review

== Minutes
The call started with a review of the task list. There were no updates at this time.

The call then moved on to the https://github.com/biometricITC/cPP-toolboxes/pull/60[Toolbox update]. This update was reviewed and discussed. The PR was updated to remove specific timeframes and specify those would be included in the modality overviews instead. This pull request was then merged into https://github.com/biometricITC/cPP-toolboxes/pull/58[TB PR #58] which was then merged as well.

The next topic was then the overview updates Brian had made in the different modality overviews about how many stored artefacts could be used in any single evaluation. Each of these was reviewed and suggestions made about them. In general it was determined that photos/videos are easy to create and so anything based on those should not use stored artefacts (so Face and Vein), while for Eye as the iris does not change, they could be kept for a period of time. Brian will update the percentages listed based on the call discussion.

Following the discussion about the number of stored artefacts, a discussion about how long to keep artefacts was next. In general the decision was that face pictures and vein would not be reused, 3D masks could be reused for up to a year, and fingerprints were subject to 3 months max. Eye images would be subject to 1 year given the stability of the iris. Brian will add new columns to the table about reuse to add in the maximum lifetime for the different artefacts.

The final topic was a discussion about how to proceed with a wider iTC review. The agreement was to send it out for a shortened review period. Brian will also coordinate with NIAP on when they are looking to release MDF v3.3 to try and match up the timing.

The call ended at 10:50am EDT.
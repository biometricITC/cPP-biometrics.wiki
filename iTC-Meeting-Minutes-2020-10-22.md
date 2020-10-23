# Agenda:

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2020-10-22

Call started at 10:00 am EDT

## Attendees

* Brian Wood
* Naruki Kai
* Clare Olin
* Fiona Pattinson
* Jonathan Rolf

## Record of Decisions
* None

## Action Items
* Brian will create a PR for the BIOSD related to [Issue #295](https://github.com/biometricITC/cPP-biometrics/issues/295) for a TD
* Brian will start work on the ESR update to the point of the boundary with a new diagram
* Brian will create the presentations for the CCUF and ICCC before the next meeting for review by the iTC

## Minutes

The call started with a quick review of the Task List. There were no updates.

There have been no comments yet on the open public review. 

Brian then announced the upload of the initial fingerprint toolbox from NIAP. He took the original Word docs and converted them to adoc before uploading them to the repository. Brian provided a quick overview of the docs, following the current format the toolboxes have been laid out in.

The next topic was a discussion of [Issue #295](https://github.com/biometricITC/cPP-biometrics/issues/295), related to how best to set examples about low quality samples. This topic was transferred from the toolboxes repo to the main repo as it was determined that while nothing specific should be added to the toolboxes, a TD should be issued for the BIOSD that would add the paper referenced in the issue to the BIOSD, possibly along with some text within the document to reference this paper. Brian will create the PR for the TD.

The discussion then turned to the CMFA proposal. It was pointed out that this work should be shared at the CCUF/CCDB session as future work for the iTC. Brian agreed and will add this to the presentations.

The discussion started on a quick review of the two use cases Brian posted, Device Authentication and External Authentication. The group focused on device authentication since that is the foundation of CMFA, and will deal with External once this has been agreed on. 

The group then started to discuss the ESR sections for CMFA compared to the current document. The resources to be protected was considered largely the same, though log data could be excluded (Naruki pointed out this is optional and had been included for things like border control systems), and Brian pointed out the the configuration data should be explicitly called out, not just "security related parameters". Attacker access was thought to be largely the same as would be attacker resources. 

The boundary though became the main discussion point. The focus was on what to include in the boundary. Brian brought up the diagram in the original proposal and pointed out that the primary boundary would have to be the CMFA engine, and that a TOE could be built from other components, but it wasn't completely clear what would technically be inside the boundary and evaluated or not. 

There was a discussion about trusting sensor input, and some examples were made, such as trusting EAP-TLS Wi-Fi connections more than a PSK connection, which would be more than a Starbucks hotspot. Similarly, a fingerprint system that was evaluated to the PPM would be trusted over a face system that was not. Exactly how that trust is combined would be the purview of the CMFA engine.

Brian said he would start working on updating the ESR with the discussion points so far and also try to create a new diagram to illustrate the point.

The next call will focus on the fingerprint toolbox that was uploaded today for internal review and agreement to publish the completed toolboxes along with a review of the presentation materials for the CCUF/ICCC meetings.

The next call will be on November 5. **EDIT: the next call will be on November 9.**

The call ended at 11:01am EDT.
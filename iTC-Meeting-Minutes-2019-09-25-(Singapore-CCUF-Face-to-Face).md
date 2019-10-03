Agenda:

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2019-09-25-(Singapore-CCUF-Face-to-Face)

The meeting started at 2pm (Singapore time)

**Attendees**

(No explicit attendance was taken, though between 25-30 people were in the meeting room)

**Record of Decisions**
* The MDFPP references in the document were agreed to be moved to the PP-Configuration

**Action Items**
* Naruki will begin work on moving the Face and Vein toolboxes into the new format
* Brian will begin work on moving the Eye toolbox into the new format
* Brian will review the FIDO Alliance Attack Potential calculations to propose cutoffs for toolbox coverage
* Brian will propose an update for the toolbox overview to point to environmental conditions
* Brian will make the proposed changes to the PP-Module and PP-Configuration to move the MDF references to the PP-Config

**Minutes**

The meeting started with a discussion about the number of subjects that should be used for testing with the toolboxes (TB Issue [#17](https://github.com/biometricITC/cPP-toolboxes/issues/17)). This had been lowered to 1 previously, but in the course of discussion it was agreed this would be listed at 3 for now with a note to the group in general to review it again after the PP has been used. By comparison it was noted that FIDO requires 10 subjects (though it was pointed out that this was for a stand alone evaluation).

The next topic was a review of the proposal for how to arrange the toolboxes in a standard format. Brian had proposed a series of folders and labeling that would be followed for all the toolboxes. This was accepted and would be used going forward. Naruki and Brian would work on the toolboxes they are focused on to migrate to the new structure.

During this discussion it was also agreed that the individual modality toolboxes should cover any environmental constraints (such as taking images under different lighting conditions) to be used in addition to the top level overview. The top level overview will be updated to refer to to this additional information in the modalities.

There was a brief question about any discussion regarding the proposed changes to the ESR, though there was no new information at the time of the meeting so nothing was discussed.

_**POST-MEETING NOTE**_

After this meeting, it was stated during the CCUF/CCDB joint meeting that an iTC can change its own ESR based on a vote by the membership. Based on this Brian will work with Naruki on creating an official vote about the proposed change to the ESR. This should be sent out the week of October 7.

Lauren Wyble from NIAP attended the meeting and provided a general update about the fingerprint toolbox. Some work has been done, but quite a bit remains. Their goal is to have this available "soon" but may not be fully available until sometime next year. There were questions about the large number of attacks that are potentially available, and at this point it was agreed that more is better, though we will try to filter it down to a representative subset most likely.

The point about the large number of attack types for fingerprint led to a discussion about using attack potential to limit what should be tested. FIDO Alliance has done this, so Brian will review the information they have and present how we could use similar or the same categories to limit the total number of potential attacks in the toolboxes.

The last discussion was about removing external-PP-specific information from the PP-Module and into the PP-configuration. The intention was to make the PP-Module more generic for inclusion with other PPs. It was pointed out that this should be fine, and that the one MDFPP requirement (for hybrid biometric) could be added directly to the MDFPP version that will be updated to work with the PP-Module. Overall this was agreed as a good idea and will be worked on with the next update.

The next scheduled call is October 24, 2019 at the normal time. Call information can be found here: http://localendar.com/public/bio-itc.

The meeting ended at 3pm.
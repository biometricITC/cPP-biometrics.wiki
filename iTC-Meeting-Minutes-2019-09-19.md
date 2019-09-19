Agenda:

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2019-09-05

Call started at 10am EDT

**Attendees**

* Brian Wood
* Fiona Pattinson
* Naruki Kai
* Albert Martorell
* Stephen Mueller

**Record of Decisions**
* None on this call

**Action Items**
* Brian Wood will make a proposed toolbox template to try to standardize the structure of the attack scripts

**Minutes**

The call started with a quick review of the task list (no changes).

The first topic of discussion was to review any feedback from the proposed ESR changes. NIAP had asked a few questions, but no further follow-up was given after responding (and no one else responded).

Brian then reviewed TB Issue [#16](https://github.com/biometricITC/cPP-toolboxes/issues/16) leading into a discussion of TB Issue [#17](https://github.com/biometricITC/cPP-toolboxes/issues/17). Naruki had commented on how to handle the PAI creation for face based on the number of subjects and environmental conditions. This proposal also called for the removal of the low resolution camera tests to focus solely on the high resolution. 

One question brought up by Brian about removing low resolution camera tests is that we will need to define the cutoff between low and high. Today we are using the front-facing camera as the definition (i.e. the front-facing camera and lower is "low" and anything above would be "high"). This will need to be discussed further.

Brian also pointed out that the current toolbox overview has only 1 test subject while this proposal has 20, so the numbers need to come into alignment.

The environmental considerations for the generation of PAI needs to be taken into account in the toolbox overview. Brian proposed that the overview be updated to specify that modalities may define environmental requirements that would need to be added to the number of PAIs created. The proposed update will likely be made after the ICCC (or during the CCUF).

The group has not yet determined whether all tests should be done to all face modalities, though with the smaller set, this would tend to be more likely.

The call then moved on to [TB Issue #18](https://github.com/biometricITC/cPP-toolboxes/issues/18) which was newly created. Naruki is proposing we assign specific editors to the modalities so it is clear who is responsible and to avoid conflicts in working. The group agreed this would be good.

Brian proposed to work on a template structure that would be more clearly defined for the modalities so it would be easier to work (and later use) the attack scripts. He will have this created before the CCUF meeting.

Lastly the group worked on the agenda for the face-to-face meeting which has been posted [here](https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2019-09-25-(Singapore-CCUF-Face-to-Face)).

The next call will be in 4 weeks at the normal time as the iTC will meet face-to-face on September 25 in Singapore.

The call ended at 10:35am EDT.
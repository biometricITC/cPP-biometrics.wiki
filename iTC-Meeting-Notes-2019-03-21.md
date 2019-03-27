Agenda:

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2019-03-21

Call started at 11pm EDT

**Attendees**

* Brian Wood
* Naruki Kai
* Nils Tekampe
* Fiona Patterson
* Shawn Geddis

**Record of Decisions**
* Pull request [TB #1](https://github.com/biometricITC/cPP-toolboxes/pull/1) was reviewed and approved to be merged
* Pull request [cPP 157](https://github.com/biometricITC/cPP-biometrics/pull/157) was approved as updates based on feedback from Fiona

**Action Items**
- Brian will work on putting together a more formal "voting/approval" process document for the iTC for voting on changes to the documentation
- Nils will hopefully hear back from BSI next week about the status on AVA_VAN and how they think this should be approached

**Minutes**

The call started with a quick review of the Task list. The cPP and SD tasks for conversion to adoc have been marked as completed.

Nils then provided an overview of some changes that were made to the repository. New branches were made for "development" in addition to the "master". The purpose here is to work regularly in the develop branch which also has a lower bar for approvals for merging (1 approval) while the master is currently set to 4 approvals for a merge from develop to master. The intent with 4 approvals is to have a majority vote to approve the change, so this can be adjusted based on the size of the iTC (Brian will work on more formal docs for this, likely with some sort of attendance to measure quorum for determining outcome on some periodic basis).

A short discussion followed. The problem was acknowledged by all participants but at the moment no specific solutions could be discussed.

Shawn (filling in for Stephanie) talked about the face toolbox that was provided, doing a quick review of the tests. This followed with a discussion about whether 2D and 3D tests should be in a single toolbox or if they should be separate. The general consensus was they should be one, though at this time it is likely that tests may only be run that apply to the sensor type (i.e. 3D tests won't be run on a sensor that only uses 2D since that seems likley to be excessive). The scope for sensor type is still something to be discussed going forward, but for now the expectation would be these will be merged.

The meeting then turned towards the CCUF and whether there were any specific topics to be addressed while there (with partial representation of the iTC and likely others). The topics thought to be needed were:
- Update from NIAP/NSA on the status of the fingerprint toolbox
- Update from NIAP on when the next iteration of the MDFPP will be published
  - This could have importance as to when the cPP will be complete and if further updates should be made to the MDFPP to integrate them now as opposed to later
- Discussion of AVA_VAN/ATE_IND/ATE_FUN and how this should be worked for biometrics and mutual recognition

The meeting ended with a continuing discussion about AVA_VAN. Nils pointed out that if AVA_VAN is required, then CC demand that the threat tables available in the CC documentation to be followed, and not to create new tables which may be more favorable to biometrics. This means likely that any lab would have at least 4 weeks (maybe 6, that is not clear) to attempt to bypass the biometric beyond what is described in the toolbox. Also, it may be hard to limit the amount of testing upfront at all. This is to ensure that vulnerability testing across all types of products is performed equally. This may be a problem with biometrics, as Nils thinks that within that time frame it is likely that he can create a new method that will bypass any existing biometric. Given this it is not clear how to possibly establish limits on the testing so as to allow solutions to be evaluated successfully until they can reach a point where this would be possible.

BSI is supposed to be meeting next week to talk about this and hopefully will relay to Nils some further thoughts about this.

There were several points of discussion about coverage and how new PAIs should be added (i.e. if the lab creates a variation that may be successful), as well as some thoughts about the iTC coming up with some targeted areas that the labs should consider specifically (as opposed to open-ended considerations, both to limit some aspects but also to help target efforts). 

The next call will be in 2 weeks, just prior to the CCUF.

The call ended at 12:17pm EDT.
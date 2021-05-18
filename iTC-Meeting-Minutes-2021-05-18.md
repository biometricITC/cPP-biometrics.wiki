# Agenda:

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2021-05-18

Call started at 10:00 am EDT

## Attendees

* Brian Wood
* Naruki Kai
* Clare Olin
* Greg Fiumara
* Greg Ott

## Record of Decisions
* None

## Action Items
* Brian will reach out to NIAP on some further opinions on the FAR/FRR values (confidence and FRR rate)
* Brian and Naruki will review the GP TEE Biometrics PP-Module for what may be used for defining the sensor security

## Minutes

A quick review of the Task List. Brian noted that the CMFA ESR was checked off.

Brian noted that the Fingerprint toolbox had been published and that the branches had all been configured.

The call then moved to the v1.1 PP-Module updates.

Brian noted that he had created [PR #326](https://github.com/biometricITC/cPP-biometrics/pull/326) to update the base PP text and also the SFR marks for consistent display. This was approved and merged before the call. 

The first topic was [PR #320](https://github.com/biometricITC/cPP-biometrics/pull/320) on the FAR/FRR values. The text change to remove "target" was agreed to, but more time is needed to investigate the minimum values to be specified. Brian had some responses from NIAP about the FAR value. He will reach out on the FRR rate and also a confidence interval for the testing. Once a response has been given it will be used to update the PR.

The next topic was [#324](https://github.com/biometricITC/cPP-biometrics/pull/324) to discuss how to know best handle ensuring the biometric system is isolated from the rest of the system. The call discussed several possible options for handling this. Naruki pointed out that we should review the GP TEE PP-Module for Biometrics for ideas about how to set the requirements. Brian pointed out that it could be possible to use FPT_AEX_EXT.4 from the MDF could be used, though this seems more limited as it would mainly focus on checking that the untrusted apps can't get to it. The ideas from the call were noted in the ticket and further updates will be made there.

The next topic was [#325](https://github.com/biometricITC/cPP-biometrics/pull/325) was a quick discussion about the BMD references. It was agreed on the call that the EA would note that is the minimum expected in the TSS for each of the listed SFRs and that the vendor is allowed to decide how much more to do in the TSS vs the BMD. Brian said he would likely start working on this before the next call.

The last topic for issues was a brief discussion about the strict guidance. This topic will be handled after the other Issues are done.

The group then discussed the timeline for completion. Brian pointed out that public review period can take 6 months, so the goal would be to finish the updates soon. The group agreed to have all pull requests submitted by June 25 so they could be accepted on the June 29 for the first round of public review soon after.

The call ended at 10:55am EST.
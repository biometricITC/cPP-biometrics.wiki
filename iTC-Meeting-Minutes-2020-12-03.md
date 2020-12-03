# Agenda:

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2020-12-03

Call started at 10:00 am EST

## Attendees

* Brian Wood
* Jonathon Rolf
* Naruki Kai
* Clare Olin
* Fiona Pattinson
* Greg Ott

## Record of Decisions
* None on this call

## Action Items
* Brian will create several pull requests based on updates to the issues discussed on the call
* Naruki will update the attack potential table for the molds and casts in the 1-1 attack
* Brian will cancel and resend the calendar invite for the call due to some confusion about the contents in the current invite

## Minutes

The call started with a quick review of the Task List. There were no changes at this time.

The first topic was [Issue #5](https://github.com/biometricITC/Fingerprint-Toolbox/issues/5). The general point of wanting to test the PAI quality was agreed to, as this would make failures in the TOE testing more likely to be PAD failures (as opposed to match failures). Greg Ott stated he would look into the known scanners (such as those he recommended for the examples list) to see if they support PAD (and if it can be disabled). Brian would update the inventory table to state that any scanner must provide enrollment/matching as well as the ability to disable PAD so this could be done on the same scanner being used to capture the print in the first place (at least for 2D species).

The next topic was [Issue #16](https://github.com/biometricITC/Fingerprint-Toolbox/issues/16) to review the updated attack potential tables. While it was agreed this was better, there were some further questions. The first was about the component column and how to make it less confusing. The proposed update listed "Mold/Cast" when the attack potential calculation was the same for both, and it was suggested this should be changed (text agreed to on the call). There was a further question about how the window of opportunity rows apply to the cast and mold. Naruki will edit the tables to take into account which component applies to which window. There is also a question about how to handle the elapsed time since each can be up to one week, and while for the rest of the rows it seems reasonable to take the higher setting of the two, the elapsed time may need to be a combination of both. This will be reviewed on the next call.

The next topic was [Issue #31](https://github.com/biometricITC/Fingerprint-Toolbox/issues/31) which was reopened based on a comment after closing. The request was to allow for a more open concept of lossless formats and to also add in the WSQ format as an allowed lossy option if needed. Brian will create a new PR for this edit.

The next topic was [Issue #32](https://github.com/biometricITC/Fingerprint-Toolbox/issues/32) about allowing interpolation. It was pointed out that resizing is likely done anyway as part of the process for printing but may be handled in the image processing instead of the printer. The conclusion of the group was to say that resizing should not use interpolation, but if it must for some reason, that a justification must be provided. Brian will create a PR for this edit.

The two remaining topics [Issue #29](https://github.com/biometricITC/Fingerprint-Toolbox/issues/29) and [Issue #30](https://github.com/biometricITC/Fingerprint-Toolbox/issues/30) will be the first topics of the next call and continued discussion will happen in GitHub.

It was pointed out that the current calendar invite has problems (some still have the older Zoom invite information). To resolve this Brian will cancel the current meeting and request everyone delete any current invite they have and send a new one out.

The next call will be on December 17.

The call ended at 11:02am EST.
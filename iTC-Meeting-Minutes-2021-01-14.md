# Agenda:

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2021-01-14

Call started at 10:00 am EST

## Attendees

* Brian Wood
* Greg Ott
* Naruki Kai
* Clare Olin

## Record of Decisions
* The Toolbox Update document was approved for publication

## Action Items
* Brian will merge the CMFA ESR to the Working branch after completing edits from the call

## Minutes

The call started with a quick review of the Task List. The Fingerprint task for publishing the initial toolbox had been checked. A few more tasks related to CMFA were added for tracking.

There were no updated on the fingerprint review at this point. There are 3 more weeks in the review period.

The first topic was to review the Toolbox update document to see if there were any more changes. The expectations for the full toolbox request were modified to be more explicit about what is expected of the requestor. It was also added that not providing everything would extend the amount of time needed for completion as well as that the requestor is expected to participate in the review process.

Once these edits were made the document was approved and merged for publication.

The second topic was to review the CMFA ESR proposal. The review started with an overview of the of the status section which had some updates based on comments from Naruki that Brian made before the call. The topic then skipped to the Use Cases section as the middle sections to this will be reviewed once some of the later details in the document are better fleshed out.

The Resources to be protected was updated to be clear that CMFA should protect anything the user can access after successful authentication, not just after CMFA.

The group discussed the Attacker access section. Part of the discussion raised the possibility of using CMFA to help ensure known enrollment. Brian noted that he would put this down somewhere (an issue was created to track this and other interesting points) for future reference. It was agreed that the different types of attacks should be left separate.

The next topic was a review of the diagram for the TOE boundary. It was agreed that the boundary seems to be correct, so the focus of the discussion was on how the components would interact. The lines were not completely clear. Brian said he would update the colors and also the description so it was clear what each connection was attempting to show in the example. Different colors would be used to show trust levels in addition to the hashed lines that showed possible alternative paths (i.e. not going directly to the CMFA Engine).

It was stated that the CMFA PAD was confusing, so the term was changed to CMFA Signal Verification. Brian said he would change this and post the updated diagram.

Brian would also add some additional description to the biometrics so it was clear why it could be directly connected vs going through the signal verification step. It was explained the intent here was that a PP-Module-validated biometric (or one that met those requirements) could potentially be trusted directly, while something that did not (such as using a non-secure execution environment for some portion of the processing) would be more like one of the "untrusted" sensors.

Next was a discussion of the ESRs themselves. It wasn't clear what the CMFA equivalent of FAR/FRR are, or how they would be measured. This would need to be further investigated to properly state that requirement. The requirement about the OE led to a question of whether this included storage (or how it related to storage), based on the diagram. It was pointed out that some secure environments utilize external storage (but encrypt the data so it cannot be read outside), and so it was recommended to change the Data Storage in the diagram to mention Secure Storage (or similar) to be clear that it was not necessarily a part of the TOE or that it was different than the Biometrics PP-Module.

Next it was asked what was the expectation for "continuous" in the CMFA. Since this could vary a lot, it was felt that this was likely an EAR. Brian stated he would propose some text for an ESR about this and create a pull request for it.

The next call will be on January 28.

The call ended at 11:04am EST.
Agenda:

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2019-02-14

Attendees:
* Brian Wood
* Nils Tekampe
* Naruki Kai
* Fiona Patterson
* Stephanie Motre
* Yamada Asahiko

Record of Decisions
* The Toolboxes will be moved into a separate GitHub project (all toolboxes will be in the same project) during the week of February 18 by Nils and Brian to try an clarify some of the work going on
* The following issues were closed: 8, 13, 15, 68. Issue 14 was assigned to Nils for review to determine if it should be closed.
* Nils will meet with BSI representatives next week to discuss their thoughts regarding AVA_VAN.1 and how it impacts the evaluation scope
  * The outcome from this will be used to reach out to the sponsoring schemes to further assist in determining the inclusion or refinement of the requirement regarding biometrics

Action Items
* Naruki will update and post the latest versions of the cPP and SD in AsciiDoc by February 19
* Toolboxes will be moved to new GitHub project by February 22
* Brian will send a Doodle survey request to the group to see if there is a better time for everyone to meet during the week (since there have been issues with the lateness of the meeting time in Asia)
  * It may be that we will need to move to alternating call times

Discussion
After the primary agenda items were reviewed, Nils brought up the discussion of AVA_VAN and how to deal with this in the cPP. He pointed out we had agreed to remove it at the ICCC, but there is still debate about that. He also pointed out that the BEATS project and BSI biometric PPs do not have AVA_VAN.

It was agreed that we need to follow CC v3.1R5, which also states that modules do not need to include their own SARs as they are inherited from the Base-PP (MDF in this case). Fiona pointed out that the MDF places restrictions on the AVA_VAN interpretation, and so it was debated whether this would be acceptable to use in the cPP module or not. 

After a lot of back and forth, the current plan is to wait and get feedback from BSI (which Nils will meet next week) and then work on putting this together as a statement to present to the sponsoring schemes. The primary concern here is that AVA_VAN would lead to likely breaking of any biometric system and hence a failure to pass. 
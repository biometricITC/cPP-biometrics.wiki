# Agenda:

https://github.com/biometricITC/cPP-biometrics/wiki/iTC-Meeting-Agenda-2020-08-13

Call started at 10:00 am EDT

## Attendees

* Brian Wood
* Naruki Kai
* Clare Olin
* Liz Louis
* Fiona Pattinson

## Record of Decisions
* The cPP Lifecycle document was approved

## Action Items
* None

## Minutes

The call started with a quick review of the Task List. The Task List has been updated for the toolbox reviews, but no other changes to status on the task list.

Brian stated there was no update from NIAP yet about updating the CC Portal for the iTC page and listing the SD as ready for review. It isn't clear when this will occur at this time.

Brian showed the updates to the website to publish the TD and how to find it on the website.

A quick review of [Admin PR #8](https://github.com/biometricITC/Administration/pull/8) was made showing the cPP lifecycle document and how it shows where the published and TD updated versions of the documents can be found (in terms of repository branches). This was accepted and merged into the administration documents.

The majority of the call then reviewed the CMFA proposal. This has been shared with the Japanese scheme as well as NIAP, but it will take some time to get any feedback from them. Brian started from the proposal section in the document which was where the last call ended.

The call mostly focused on the boundary of the TOE, and how this should be considered. There were several questions discussed:

### Should the TOE include the sensors used for input or just the core engine?
Brian said this was a key question. If the sensors have to be directly included, then the scope of the evaluation will grow very large (and potentially very difficult). Fiona agreed that this could cause a lot of scope growth, though it wasn't exactly clear how to handle it.

Brian suggested a way to do it is by the iTC establishing a "Trust Level" for each type of input that would show how high to rank the input from the sensor. He suggested for example that a biometric that has been evaluated to the BIO PPM would be assigned a higher Trust Level than one the vendor just affirmed (i.e a 5-8 for an evaluated biometric vs a 1-3 for a vendor affirmed one, on a scale of 10). The expectation would be that higher trust has some sort of higher requirements behind it. Another example was using location from the device where the CMFA engine is located vs using location from a wearable device. If the location is coming from the device making the calculations it may have a higher trust level compared to something coming externally (though this could flip depending on the type of input). 

Brian stated his goal was to minimize the amount of actual evaluation that would be required of the input sensors, allowing the Trust Level expected by the vendor to proxy the evaluation of the inputs. Given that the expected use case would be mobile devices (or maybe IOT), it seemed like some of the sensors may be reviewed (to some extent) by the base PP (i.e. the MDFPP).

Brian also expected that the trust levels would be set in the PP. Some sensors could have options (i.e. evaluated vs vendor affirmed, local or remote) that may change the trust level, but the levels would be set in the PP and not specified by the vendor, only chosen.

### If a sensor is included, what should the requirements look like?
Brian figured there would be on average 3-5 SFRs for any sensor that would be included in the evaluation. Following along the lines of the biometric modalities in the current PPM, he would expect something that would cover roughly:

* what the input information is
* How the input is gathered/provided to the CMFA engine
* The trust level of the input
* Maybe something about calibration of the sensor input
* Maybe something about how the sensor protects against attacks in a way that can be used by CMFA

The expectation is that there would be a few requirements common to each input, but some would be unique to each.

### Should there be a difference in trust if an input component has been evaluated than if it isn't?
Brian stated that he expected this would be the case. Fiona was not sure this should be the case, since it isn't clear how the sensor on its own is necessarily "better" if it has been evaluated (vs not). This may be specific to the few inputs that can be evaluated (or may be reviewed as part of the base PP).

### What should the initial list of sensors look like?
This was not determined. The 12 in the proposal were just things that were currently available that could be used. This could be expanded (or contracted). It is also possible that the biometrics could all be considered a single set of requirements instead of separate sets for each one. Brian stated this is something the group would have to decide on and gave some possible additional examples such as walking gait that aren't included here but which have been talked about as possible inputs in different scenarios. 

### Should the vendor be allowed to add their own sensors that has not been added?
Brian initially stated that a "blank" requirement could be added that would let the vendor fill it in. Claire said she was not comfortable with this idea, to which Brian stated that this could (and should, actually) be handled through the BIT process. Whether it would be considered a TD to add a new input or a full update could be decided by the iTC as a whole (probably OK as a TD). This would force the vendor to provide the expectations up front for review by the BIT and work out any issues with how acceptable the input would be before an evaluation.

### Should there be something like PAD for the sensors, or just for the CMFA as a whole?
Liz pointed out that PAD should be for the whole CMFA, not just individual components (which may be handled on their own by that system). So that the failure of more than 1 inputs could be tested (i.e. changing time and moving a wearable away from the device). We would probably have to lay out a broad framework since all the systems are likely to have different inputs, so a varied idea of PAD.

### How should error rates be calculated (what do error rates mean, individual component errors, or for the system as a whole)?
Not really sure here at this point. The groups seems to lean towards the system as a whole.

As the meeting wrapped up, Brian quickly reviewed some of the final points in the proposal, that they largely follow what the BIO-iTC already have, such as basic attack potential, protection of the same types of resources (since it is still authentication). 

Brian also thought that it may be necessary to specify a number of inputs of each type for the CMFA. For example, one biometric and 3 sensors. It may also be useful to have on sensor as "off device" such as a wearable, but it wasn't clear if this should be forced (though it seemed likely to be the most common use case at this point).

The proposal will be discussed again in 2 calls (4 weeks).

The next call, coming after the end of the first comment period, will focus on issues that have been submitted in preparation of the next updates.

The next call will be on August 27.

The call ended at 11:02am EDT.
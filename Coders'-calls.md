Coders call calendar: https://telecominfraproject.github.io/oopt-gnpy/calendar.html

Coders' backlog: https://github.com/Telecominfraproject/oopt-gnpy/issues/525

# calls minutes

## 2026-01-21
### Discussions and action items
- one issue left to answer
- 2 patches still need a review (Andrea and Renato)
- esther to add the pep8 job
- esther to update all dependencies (breaking change)

## 2026-01-14
### Discussions and action items
- 2 issues : AP Esther to review on fiber loss coef and explain
- 1 discussion item on adding excel input for multiband: lets add that on backlog
- review is done for many patches: Andrea wil merge the one from giacomo and esther, the other ones.
- esther to add the pep8 job on github
- esther to update all releases for dependency
- API: Renato is adressing the tests, dedicated call might be needed.


## 2026-01-07
### Discussions and action items
- review of giacomo patches to address the bug #549 

## 2025-11-26
### Discussions and action items
- rx_power: handling the ranges is OK, but penalties should be computed as SNR (like tx_osnr) and not as penalty added on received OSNR 
- libyang: issues with python3.13 ! 
- api: question


## 2025-11-19
### Discussions and action items
- issues: #544 and #545 and #547 still pending. Filip will adress #547
- rx_penalty under preparation. penalty calculation may miss the dependance on received SNR value. To be discussed on a coming call.
- discussion on tilt target issue (#471): Andrea is preparing a quick fix
- discussion on multiband and in particular S band simulation... 
- bug found on lod_coeff rounding in element: leads to an error when loss_coef is defined as a vector: issue to be opened.  

## 2025-11-12
### Discussions and action items
- project does not seem visible by everybody - > esther needs to solve this.
- issue with environment system, because of non allowed writing files in windows, running pytest fails. Giacomo propose a change to be independnant on the system.
- new issue on how-to-use: -> esther

## 2025-10-29
### Discussions and action items
- discussion regarding tilt +1 bug

## 2025-10-15
### Discussions and action items
- a github project has been set up to manage issues and work progress

## 2025-10-08
### Discussions and action items
- integration of v2.13 in api
- questions on Hamze simulation that do not behave as expected. Hanze will post the set so that we can investigate. 

## 2025-09-17
### attending
Giacomo, Vittorio, Filip, renato, Andrea, Esther
### Discussions and action items
- quick review of issues and discussion items: 
  - action pending for Esther to answer (https://github.com/Telecominfraproject/oopt-gnpy/discussions/531 and https://github.com/Telecominfraproject/oopt-gnpy/discussions/534) 
  - for Andrea and Renato (on amplifiers advante type data preparation https://github.com/Telecominfraproject/oopt-gnpy/discussions/530)
  - Esther : patch needed for issues #537, documentation for issue  #536
  - esther: clean the issues as much as possible
- next release: we wanted to have a 3.0 but too short time to handle non backwrd compatible changes on frequency definition before ECOC we wanted to add in this release. decision to make a 2.13 with all the patches that are ready. Esther waits for comments/change requests by the end of next week before merging and releasing.


## 2025-09-03
### attending
Giacomo, Vitorio, Filip, renato, Esther
### Discussions and action items
- merging the patches, Renato checks the patch on openpyxl on his Mac. Ask some one that use xls file to test the patch.
- Github Discussions items: 
   - on advanced model: Renato investigated and created some workflow and script to create the nf fit coefficient
   - interstage loss: Esther to answer
   - gnpy.app : Esther to answer
- Github issues:
   - self.estimated_gain is not defined in RamanFiber #536: was answered but this needs some documentation improvement.

## 2025-08-27
### attending:
renato, esther, Vitorio, Andrea, Giacomo
### Discussions and action items
- the utf \u2192 string is causing issues on MacOS: the group agreed to replace it with "->"
- next release will be 3.0. we will take this opportunity to change center frequency start to 0 (issue #449
and naming for frequency borders of amplifiers (idea is to match with some standard names)


## 2025-07-02
### attending:
renato, esther, giusi, vitorio, Andrea
### Discussions and action items
- documentation missing for DGT , ripple, ... to populate advanced_config model.  - > need to improve and put in a single place.


## 2025-06-25
### attending:
renato, esther, giusi, vitorio, bruno, Andrea
### Discussions and action items
- extra_config out of json-io should not be path! Esther to correct
- link to the workshop slides : in the documentation ?, the recording ?
- discussion on units of PMD. Bruno noticed some inconsitencies in param.. needs investigation


## 2025-06-11
### attending:
Renato, Vittorio, Esther, Giacomo, Andrea, giusi
### Discussions and action items
- yang utils: provide output in the format of what the user used as input
- api: esther needs to adapt yangs and create a new yang for the api input and output.

## 2025-06-04
### attending:
Renato, Vittorio, Esther, Bruno, Giacomo
### Discussions and action items
- review of patches: the work on yang is disrupting user experience and may justify to jump on v3.0
- review on the slides for PSE webinar

## 2025-05-28
### attending:
Renato, vittorio, Esther, bruno, Giacomo
### Discussions and action items
- headers in all file + Authors.
- eta use in autodesign : OK for Giacomo, reuse the science utils
- question on other params in API content: add extra_configs, extra_equptemnt, sim-params, and other arguments

## 2025-05-21
### attending:
Renato, vittorio, Esther, abhishek, toshimasa, adrea, gert, bruno,
### Discussions and action items
- api: review of patches. next work will be on a possible endpoint for autodesign
- review of 2 recent dicussions: on the usage of spectrum, on network autodesign. The last one shows the documentation needs improvement en autodesign be more flexible with parametrize ref span loss
- review of backlog items and discussions

## 2025-05-14
### attending:
Renato, giacomo, Andrea, vitorio, Esther
### Discussions and action items
- gerrit repo for API is not aligned to github: need to realign the branches.
- API: exploring capability of swagger and finalizing some documentation
- variable load case: prez from Andrea. The proposal is to refactor the way of propagating signal in elements in order to avoid confsion for noise and loss computation. This will change the current propagate function in all elements. This changes will add accuracy especially in the case of low loaded spectrum but also for very noisy system.

## 2025-04-30
### attending:
Renato, giacomo, vitorio, Esther
### Discussions and action items
- discussion with Teraflow. could be good to connect to TransportPCE as well
- variable load case

## 2025-04-10
### attending:
Andrea, Renato, giacomo, vitorio, gert, Kevin, Esther
### Discussions and action items
- renato: tests added on the API. Discussion on version in api route endpoint: we prefer to keep it (and only use minor 0.1 not patch 0.1.1)
- use wiki page to list coders call minutes and ways to connect
- backlog review: discussed parallel links and spectral loading. Esther to post The corresponding file on issues https://github.com/Telecominfraproject/oopt-gnpy/issues/525
- pypi: everything set and need a new tag to properly run, planned friday 18/04
Coders call calendar: https://telecominfraproject.github.io/oopt-gnpy/calendar.html

Coders' backlog: https://github.com/Telecominfraproject/oopt-gnpy/issues/525

# calls minutes

NEXT CALL: NEXT YEAR ! 2027-01-13

## 2026-12-16:
- gnpy-api: discussion on the CRUD functions Renato is proposing
- Wiki page update


## 2026-12-09:
- patchset [parallel_links series](https://review.gerrithub.io/c/Telecominfraproject/oopt-gnpy/+/1253304/6): missing one review.
- patchset [Raman fix](https://review.gerrithub.io/c/Telecominfraproject/oopt-gnpy/+/1240690): almost ready: quick check needed by Andrea
- patchset [library validator](https://review.gerrithub.io/c/Telecominfraproject/oopt-gnpy/+/1257866): waiting for review from Oscar
- patchset [bugfix receiver noise](https://review.gerrithub.io/c/Telecominfraproject/oopt-gnpy/+/1257372): waiting for CLA template from Arturo
- patchset [python3.13 support](https://review.gerrithub.io/c/Telecominfraproject/oopt-gnpy/+/1252632): ready for merge
- pull request [single ended transceivers](https://github.com/Telecominfraproject/oopt-gnpy/pull/584): assigned to Esther
- Introducing rx power range leads to issues on ROADM drop directions. Need to correct the behaviour of target powers.
- Discussion on EDFA element: currently element applies gain correction due to saturation during propagation directly on the Edfa element. This changes the configured gain for the next simulation. However elements are deepcopied before any propagation, so that each element is only used once, even in case of multiple propagations. This is ensured by the request.py script. This is not a good practice to rewrite design config, and Giacomo suggested an alternative to avoid this and the deecopy of elements.

## 2026-12-02:
- dark fiber: ready for the merge
- parallel links: still minor bugs to resolve on several related commits (action Esther). Add Oscar as co-author.
- support of python3.13: Renato to correct typos and wrong versions on setup of oopt-gnpy-libyang
- andrea to check [patches](https://review.gerrithub.io/c/Telecominfraproject/oopt-gnpy/+/1257563)
- next piece (before christmas): change on PMD units inputs, additional parameters for IP/WDM purpose

## 2026-11-25:
- dark fiber: let's reserve that for non amplified links. and make that clear in the documentation
- issue #580: Andrea will take care
- discussion on how to integrate system margin with Q margin calculation: should be integrated on the line snr before adding transceivers noise contributions

## 2026-11-18:
- review of patches
- PMD values use various units in the library (user interface). We propose to introduce new parameters (with ps units only), and make the previous one obsolete but supported for a while

## 2026-10-21
### Discussions and action items
- review of code
- MCP implementation: stateful server is needed! Let's see how to implement it.

## 2026-10-14
### Discussions and action items
- we agreed to represent occupation on a separate file containing per channel path with its source characteristic (baudrate, ...). We assume that the equalization of those channels follows the ROADM rules (no need to describe a level of power). Then this is translated into a useable set of data in each ROADM element in GNPy , per degree as a list of channels. The actual noise modelling in empty spectrum section will be modelled per OMS (no propogation of noise across the ROADMS, as we assume this is filtered out). Esther to amend the slides to represent this.
[GNPy_variable_loading_for_discussion.pptx](https://github.com/user-attachments/files/33760853/GNPy_variable_loading_for_discussion.pptx)


## 2026-09-23
### Discussions and action items
- parallel omses: the patches are ready for review. They currently target the "protection" use case. If we want to adress the capacity use case (filling one link and then the other parallel one), then we need to change the current way GNPy is working ie, separated path computation and spectrum assignment stages. Let's use one of our call to discuss that.

## 2026-09-02
### Discussions and action items
- 14/10: the call will be dedicated to discussion on variable load and empty space. Esther to prepare some slides
- Jenny's patches to be rebased on v3, and all patches ready for v3.0
- review of backlog item to prioritize and remove obsolete items

## 2026-08-26
### Discussions and action items
- new patch release published v2.14.2
- libyang: we go for the new release with Renato branch
- patches review
  - if possible make change for the transceiver role before 5th september, and mute the warning on the test on patch https://review.gerrithub.io/c/Telecominfraproject/oopt-gnpy/+/1241359. If this is OK and reviewed by Toru before 5th, we integrate the series into v3.0. If not this will be left for a feature release 3.x.
  - associated to rx power range, we decided to use the tx power range to set power value of services when mode is selected: let's use the max value.
  - patch from Jonas https://review.gerrithub.io/c/Telecominfraproject/oopt-gnpy/+/534731 : Andrea verifies if we can drop it (second check needed).
- new patch associated with this topic https://review.gerrithub.io/c/Telecominfraproject/oopt-gnpy/+/1246873: lets use slot_width attribute of spectral info, but raise an error if spectrum is not homogeneous. Only in the case of openroadm computation.


## 2026-08-19
### Discussions and action items
- back from holidays!
- review of patches
   - bug in dispersion: fix: Cumulative Chromatic Dispersion directly from fiber dispersion... test added, be added in v3.0
   - bug in cli: fix: bug! transmission did not consider service, reviewed, Esther to merge and make a patch release
   - bug in science utils: feat: enhanced calculate_spontaneous_raman_scattering function in science_utils ... Andrea to review
   - patch f_min: fix: start with channel[#0](https://github.com/Telecominfraproject/oopt-gnpy/issues/0) submitted and reviewed. will be included in v3.0

## 2026-07-01
### Discussions and action items
- review of patches
   - bug in dispersion: fix: Cumulative Chromatic Dispersion directly from fiber dispersion... Andrea will add a test
   - bug in cli: fix: bug! transmission did not consider service, andrea to review
   - bug in science utils: feat: enhanced calculate_spontaneous_raman_scattering function in science_utils ... Andrea and Giaccomo to review
   - old discussed change let 's start propagation on f_min: fix: start with channel[#0](https://github.com/Telecominfraproject/oopt-gnpy/issues/0)
- We agreed to use the test_ci branch to run ci test before submission.

## 2026-06-17
### Discussions and action items
- renato patch: decrease by a factor on 10 the conversion time from yang to legacy. Esther to test speed.
- gerrit replication on github still failing. issue is under investigation  with Arturo's help
- Esther to push a patch on f_min breaking change 

## 2026-06-10
### Discussions and action items
- we discussed about the issue on parallel links and the solution to solve it. This brought us to the way we could model connectivity (add-drop directed/contention/colored) in roadm and avoid adding too much complexity on the path computation engine.
- v3 are all validated https://review.gerrithub.io/q/project:Telecominfraproject/oopt-gnpy
- api fix to be merged and patch release to be done https://review.gerrithub.io/c/Telecominfraproject/oopt-gnpy/+/1238153
- regarding libyang: we wait for Jan's feedback on the PR https://github.com/Telecominfraproject/oopt-gnpy-libyang/pull/5


## 2026-06-10
### Discussions and action items
- select mr to be in v3.0
- giusi MR preparation

## 2026-06-03
### Discussions and action items
- Jenny presented the progress on the receiver model integration, discussion on the penalties and ways to use the resulting total_osnr including transceiver contribution.

## 2026-05-27
### Discussions and action items
- Esther working on issue https://github.com/Telecominfraproject/oopt-gnpy/issues/564.
- Esther will check openconfig definitions for the tx power range definition in Library as suggested in https://github.com/Telecominfraproject/oopt-gnpy/issues/565
- Giusy: presentation of a possible issue on Raman formula. Will submit an MR on gerrit.
- Renato: API moving to fastAPI! integrate some swagger/OpenAPI. Not ready yet
- python 3.13: lets first add a boundar on master gnpy     oopt_gnpy_libyang>=0.0.14<0.1.0  before releasing.


## 2026-05-20
### Discussions and action items
- python 3.13: tests and packaging seem OK, let s make a oopt-gnpy-libyang release!

## 2026-05-06
### Discussions and action items
- Tx receiver contribution progress by jenny
- Renato tested on python 3.13 but there are excel issues
- feature on tx_power requested on github
- guidance requested on add-drop stages with variable gain amplifiers

## 2026-04-15
### Discussions and action items
- fiber  slope: andrea needs to check if values make sense
- new bug : https://github.com/Telecominfraproject/oopt-gnpy/issues/564
- esther to test the libyang solution locally (ubuntu) on python 3.12, 3.12, and renato also on Mac

## 2026-04-08
### Discussions and action items
- libyang issue with python 3.13: Renato almost solved: need some testing with integration in gnpy on different suports
- we prepare v 3.0. Let's start with the recent patches (https://review.gerrithub.io/c/Telecominfraproject/oopt-gnpy/+/1233685/1)
- The new tag for the API has been issued

## 2026-04-01
### Discussions and action items
- libyang issue with python 3.13: Renato is trying to solve this (see his branches on https://github.com/Telecominfraproject/oopt-gnpy-libyang)
- esther to make a new tag for the API

## 2026-03-25
### Discussions and action items
- andrea to check https://review.gerrithub.io/c/Telecominfraproject/oopt-gnpy/+/552800
- keep this https://review.gerrithub.io/c/Telecominfraproject/oopt-gnpy/+/1208322: as a check for future changes
- Esther to check if the reste of the MR are still relevant of not
- @all: please try the -o added on gnpy-transmission-example, and check if produced results are fitting your needs
- https://review.gerrithub.io/c/Telecominfraproject/oopt-gnpy/+/1233686/1: this pathc forces all gnpy json output to be compliant to Yang models
  - one way to check compliancy : gnpy-convert-yang --validate <filename>
  - and let's write for coders some guidelines to follow when adding a new output parameter
- rx power penalty still under development with orange...

## 2026-03-04
### Discussions and action items
- Florian patch: Andrea suggests to use the ref frequency from fiberparam, to define a ripple instead of a look up table and to move the code to io, so that we param only deal with one definition of loss coef per frequency
- Raman test patch to be reviewed
- Total loss patch: same principle: make the proper change in json io and keep parameter unchanged.
- Renato found a bug on yang to legacy conversion for Raman fiber
- new patch on detailed element mettrics to expose: started a review in the coders call: we think this kind of feature would better fit in cli rather than request. Review still to be done


## 2026-02-25
### Discussions and action items
- Florian patch rebased and waiting for review
- new patch on cli results to be reviewed
- API: renato is solving the *integration of GNPy v2.14 (impact on tests result.json)
- discussion on C+L results from Hamze


## 2026-02-11
### Discussions and action items
- old patch from Florian on fiber slope to be rebased and reviewed: especially useful for multiband case
- we need to update the onboarding guides on the wiki -> esther
- We received 2 contributions wia a PR: this will follow the review process on github
- renato explored some solution to upgrade oopt-gnpy-libyang and support python 3.13 

## 2026-02-04
### Discussions and action items
- old patch from Florian on fiber slope to be rebased and reviewed: especially useful for multiband case
- esther to make a release before the 05/02 to have a dependency intiegrable into gnpy-api
- Andrea to merge patch from giacomo and review remaining patch on --path options in transmission script 

## 2026-01-28
### Discussions and action items
- oopt-gnpy-libyang does not support python 3.13. In general we need to see if there can be new releases for this dependency. Check with Jan, and eventually contribute if needed. Libyang-python exists but can not be shipped as a dependency without installing libyang separately... so not an alternative for now.
- issue on spacing -> Andrea suggest that this spacing is redondant and that we should use power spectral density with a ratio stating the baudrate/spacing
- the difference between yang and legacy for loss_coef: wthe format for loss coef per frequency is not the same. Esther to send the explanation
- api: Renato is ready for a 0.2 release of the API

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

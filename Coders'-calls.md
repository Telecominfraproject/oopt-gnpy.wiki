# calls minutes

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
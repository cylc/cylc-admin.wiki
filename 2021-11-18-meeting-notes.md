## Any important new issues?

- Cylc 8?
- Do we need another Cylc 7 bug fix release?:
  - https://github.com/cylc/cylc-flow/pull/4518
  - https://github.com/cylc/cylc-flow/pull/4516
  - *yes we do, some sites operational with Cylc 7 for a good while yet*
  - *let's get the PBS long job ID fix in too (DM has a hack fix for it already)*


## Quick summaries of what we've each been working on, main issues and problems, etc.

### OS

- 8.0b3 release
- Rose Python CLI: Bash -> Python


### RD

- Updating/fixing GH Actions release process
- Working with Tim on disallowing nested installs - [cylc-flow#4442](https://github.com/cylc/cylc-flow/pull/4442)
- Working on type/attribute errors in UI server - [cylc-uiserver#271](https://github.com/cylc/cylc-uiserver/issues/271)
  - Question: [cylc-flow#4523](https://github.com/cylc/cylc-flow/issues/4523)

### HO
- mostly: marathon doc upgrade for Cylc 8

Questions:
- aborting a retry sequence in Cylc 8, without ``cylc reset``
- (SoD with cycle offset errors in the graph?)

### MH
- Getting the user who executes the command in the UI logged in the workflow log
 [cylc-flow#4522](https://github.com/cylc/cylc-flow/pull/4522) and [cylc-uiserver#288](https://github.com/cylc/cylc-uiserver/pull/288)
- Removing suite.rc/flow.cylc symlink [cylc-flow#4506](https://github.com/cylc/cylc-flow/pull/4506).
- Reviewing

Questions: 
- Scrap configurability of comms timeout? https://github.com/cylc/cylc-flow/issues/4112,
  - *bump config issue to 8.x; issue is must be configure on remote platforms as
    well, but that's OK*
  - *leave the --comms-timeout CLI option, it actually works*
- Are we happy for other users' ui-servers, available in pulldown menu in UI, to be configurable? https://github.com/cylc/cylc-uiserver/issues/273
  - *yes (user decides who else's UIS they want look at if authorized)*
  - *also need access to other hubs (probably another browser tab)*

### AC
- multiples views driven by the UI shared datastore alone
- *tableview PR: let's get is merged now; further improvements as follow-up*

### TP
#### Still in progress
- Reviewing Oliver's Rose CLI → Python change.
- No recursive install - waiting on Ronnie's finessing
- Only Run Cylc Rose once - nearly done
- [Cylc 7 Bug](https://github.com/cylc/cylc-flow/pull/4518)
#### Done
- Fixed UIS bug for Dave and min weird groups config (probably a common issue here)
- Review of Config Spec internal docs - painful, but less painful than I feared.
- Messy CYLC_WORKFLOW_NAME/ID follow up 😞 
#### Questions
Can we review where we are at with the wrapper script changes?

### DS

## TODO

**8.0b3 release**
- *new conda outputs new documenting*
- *cylc-uiserver dependent on graphql-ws, BK and HO are maintainers of the conda-forge package. We're two releases behind (need merge). Should ping the pypi package owners to see if they are willing to take it on*
- *need to update admin release process docs with graphql-ws*


cylc-flow
- [8.0rc1 open issues](https://github.com/cylc/cylc-flow/issues?q=is%3Aopen+milestone%3Acylc-8.0rc1)
- [8.0 open issues](https://github.com/cylc/cylc-flow/issues?q=is%3Aopen+milestone%3Acylc-8.0)

cylc-ui
- [1.0 milestone](https://github.com/cylc/cylc-ui/milestone/3)
- UI post 1.0 can do a continuous release process to get new features in

cylc-uiserver
- [1.0 milestone](https://github.com/cylc/cylc-uiserver/milestone/2)

## Priorities

## Open RC1 Questions

https://github.com/cylc/cylc-flow/issues?q=is%3Aissue+is%3Aopen+label%3Aquestion+milestone%3Acylc-8.0rc1

## AOB?

[Open Questions](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+label%3Aquestion+org%3Acylc)

## Next videoconference

- *30 Nov: 8.0r1 issue triage; and decide if we release in December.*
**Apologies**

- (BK)

**Sites**

Any new Cylc 8 issues?
- no

**Quick summaries of what we've each been working on, main issues and problems, etc.**

OS
- reviewing!

RD
- [Sinking my teeth into UI development](https://github.com/cylc/cylc-ui/pull/810)
- [Reduced cylc-flow `_remote_background...` test flakiness](https://github.com/cylc/cylc-flow/pull/4465)
- [Disallow implicit tasks in Cylc 7 back-compat mode when `rose-suite.conf` present](https://github.com/cylc/cylc-flow/pull/4460)

HO
- lots of PR reviewing and merging
- investigating cross-user hub 
- UMP contract (truncated "tranche 3" + "tranche 4")
- lining up the BK -> AC handover 

MH
- Authorization follow-up questions to discuss
- Reviewing
- UI Familiarisation
- Auth docs

TP
**Done**
- CYLC_W_NAME => CYLC_W_ID [and lots of follow up]
- 2 Small UI changes (mostly training)
- Assorted documentation & small fixes

**In progress**
- Differentiate between Cylc config not set and config not a config.
- Avoid recursive installation
- Stop Rose 2019.x fiddling with Cylc 8 installs.
- Cylc 8 timezone default == UTC

DS
- upgraded graphql-ws in the UIS: `-160/+16` code lines :+1: 
- understands the delta processing bug and has a fix in the works
  - will need quick reviewing once the PR is up


## TODO

cylc-flow
- [8.0b3 open issues](https://github.com/cylc/cylc-flow/issues?q=is%3Aopen+is%3Aissue+milestone%3Acylc-8.0b3)
- [8.0rc1 open issues](https://github.com/cylc/cylc-flow/issues?q=is%3Aopen+is%3Aissue+milestone%3Acylc-8.0rc1)
- [8.0 open issues](https://github.com/cylc/cylc-flow/issues?q=is%3Aopen+is%3Aissue+milestone%3Acylc-8.0)

- final beta release with Jupyter Server, optional outputs, and distributed spawner...
- "Release candidate 1" - once major features are frozen (once current PRs are in)

cylc-ui
- [0.6 milestone](https://github.com/cylc/cylc-ui/milestone/9)
- [1.0 milestone](https://github.com/cylc/cylc-ui/milestone/3)

- UI post 1.0 can do a continuous release process to get new features in

cylc-uiserver
- *Next UIS release should be all the multi-user multi-server functionality*
  - another beta release with J-server

- [0.6 milestone](https://github.com/cylc/cylc-uiserver/milestone/7)
- [1.0 milestone](https://github.com/cylc/cylc-uiserver/milestone/2)

## AOB?

New team member AC has been indoctrinated by BK. First cylc-ui issues to start on?
- A few of easier reviews and changes?
- Tableview + finish datastore-driven view framework

Reminder of BK's final docs and notes:
  * https://github.com/cylc/cylc-ui/wiki/Architecture
  * https://github.com/cylc/cylc-ui/wiki/Development
  * https://github.com/cylc/cylc-admin/wiki/2021-10-22-Bruno's-leaving-notes

[Open Questions](https://github.com/issues?q=is%3Aopen+is%3Aissue+archived%3Afalse+label%3Aquestion+org%3Acylc)

## Next videoconference

- ~2 weeks, day time NZ?
- let's go back to Element VC, not Teams (we are an open source project :-) 

## Meeting Notes

- HO: UIS spawning by hub requires J-Hub "admin user" status, or target UIS running already
  - upcoming changes in J-Hub and J-server may help us address this without modifying the hub code
  - try a custom hub service (that can be permitted to do just what we need)?
  - *not a super high priority right now* because single-user use is now much easier
  - worth posting a question to the JupyterX forum?

- MH working on the xsrf issue, then authorization config validation

- beta-3 release by end of next week if possible. Needed:
  - DS delta processing fix
  - MH cylc-ui PR for greying out unauthorized operations
  - MH to look at the mutations not loaded issue too
  - (all cylc-ui 0.6.0 issues if should be done)

- but note many of us are taking leave during this time: NZ 4-day weekend, most UK people taking several days to a week off





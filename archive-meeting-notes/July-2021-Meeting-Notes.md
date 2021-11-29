
Apologies:
- DS

## Cylc 7 next release
- minor bug fix(es) - GUI and `cylc review`
- need to avoid messing with Cylc 8 run-dirs

## Cylc 8.0b2
- almost done?
- 9 open issues, most closed by current PRs? https://github.com/cylc/cylc-flow/milestone/93

### Cylc 8.0 

What's still TBD?
- BUG: `cylc reinstall` nukes scheduler work dir
  - MH: easy to fix (skip log, work, share)
- **optional/expected outputs**
- intelligent host select (~done?)
   - still in review with OS
   - (w/o platform from platform groups - follow-up)
- authorisation (~done?)
   - documentation added (auto-gen)
   - ready for review!
   - OS fixing an error on his JupyterServer branch
- integer flow labels (~done)
   - (HO almost review-able)
- infer run number (~done)
   - ready for review
- UI: hierarchical gscan (~done)
   - ready for review
   - possible performance improvements as follow-up
   - sorting bug pending review (separate fix PR)
- UI: table view (~done?)
   - missing multi-jobs
   - and sorting
   - and columns not configurable
- a bunch of ~smaller PRs
- anything else?
  - 94 Open Issues :scream: https://github.com/cylc/cylc-flow/issues?q=is%3Aopen+is%3Aissue+milestone%3Acylc-8.0.0
  - VC next week OS, DM, HO
  - need to decide any that are critical, and bump the rest
- JupyterServer changes will probably be good to go!
  - new release of J-S thanks to OS
- Universal ID?
  - not a breaking change
  - CLI implementation easy, pushing it throughout the system
- Graph view is 8.x
- Static graph view essential??
  - tide us over: sed, `cylc graph --ref`, dot => PNG. About an hour's work!
- RELEASE DATE?
  - "September hard deadline"? (If possible!) If not, a lot of beta users with heavy use
- documentation!
  - review issues
  - Quick Start Guide: simple as possible

## AOB?
- UMP contract
- "semi-absolute triggers"? (Yikes) https://github.com/cylc/cylc-flow/issues/4316
- post-8.0 stuff in progress
  - GraphQL subscriptions at the scheduler 
- next meeting?
  - DM are from 18 August
  - ~Tuesday 17th August, same time
- JR: a week in August to do a POC, at BOM
- MO has some include/exclude-at-startup suites, is SOS-specific. Is impossible to support with SoD? Need to obsolete it, or say "unsupported" and point to a migration page. Probably easily down with "optional outputs". Note an 8.0 blocker
- put links to migration guide in certain error messages

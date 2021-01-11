Cylc 7.8.7/7.9.2 released
- deployed at MO and NIWA, no probs

Event-driven datastore PR: almost done

`rose suite-run` migration:
- `cylc install`, reinstall, run1/2/3 dirs, `rose-suite.conf` plugin
- `cylc clean`
- *done by end of Jan, if not before*

UI
- editable mutations
  - *only thing missing is testing*
- delta-driven gscan
  - *need to check workflow "unregister" comes through as a delta*
  - *DS: workflow status flicker hopefully fixed by event-driven PR*
  - *if WF started from UI, need to trigger an immediate scan (config 5 sec delay at the moment)*
- message triggers (almost done?)
  - *choose ellipsis demo, with mods*
- hierarchical gscan
  - a bit longer, needs deltas
  - (*needs more to the datastream? DS*)

### TODO for cylc-8.0b0 (by end of Feb):

UI
- finish existing PRs

UIS
- minimal mutation-driven services: start stopped flows
- (authorization, if time)

Scheduler
- finish existing PRs
- finish task state rationalization: queued as xtrigger (plus some trivial renaming?)
  - queued as xtrigger
  - *(need to consider behaviour of multiple queues ... global queues)*
  - *(ditch the trivial changes)*

- (delta-driven TUI? - nope; beta-1+)

Docs?
 - *HO to consider minimal requirements for beta?*

Other:
- JR has time on Cylc 8 now :tada:
